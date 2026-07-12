# 08-orchestration · cx（从 journal 重建）

> 本文件由 workflow 结果重建（该 agent 完成了分析但漏写盘）。

## 核心结论

Codex 有重型子 agent 编排（V1/V2 两代 + CSV 批量作业），子 agent 是长活的完整 Session/Thread，靠"邮箱+加密 inter-agent 消息"异步通信与回传结果，而非一次性 Task/handoff RPC；宏观 plan/TODO 工具只是纯展示、无调度语义。

## 关键文件

- `codex-rs/core/src/agent/control.rs:94`
- `codex-rs/core/src/agent/control/spawn.rs:230`
- `codex-rs/core/src/agent/control/execution.rs:59`
- `codex-rs/core/src/agent/control/residency.rs:79`
- `codex-rs/core/src/agent/registry.rs:80`
- `codex-rs/core/src/agent/role.rs:305`
- `codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs:40`
- `codex-rs/core/src/tools/handlers/multi_agents_v2/wait.rs:178`
- `codex-rs/core/src/tools/handlers/multi_agents_v2/message_tool.rs:60`
- `codex-rs/core/src/tools/handlers/multi_agents_spec.rs:711`
- `codex-rs/core/src/tools/handlers/agent_jobs.rs:156`
- `codex-rs/core/src/tools/handlers/plan.rs:62`
- `codex-rs/core/src/tools/parallel.rs:131`
- `codex-rs/core/src/tools/spec_plan.rs:343`
- `codex-rs/core/src/session/input_queue.rs:35`
- `codex-rs/core/src/session/handlers.rs:290`
- `codex-rs/core/src/session/mod.rs:1862`
- `codex-rs/core/src/session_prefix.rs:27`
- `codex-rs/protocol/src/protocol.rs:737`
- `codex-rs/protocol/src/protocol.rs:2999`
- `codex-rs/core/src/config/mod.rs:207`

## 详细发现

## 编排全景

Codex 的子 agent 编排是"重型"的，且**三套并存**：多 agent V1（legacy，feature `Collab`）、多 agent V2（collaboration，feature `MultiAgentV2`，默认新路径）、以及 SQLite 落库的 CSV 批量作业 `agent_jobs`。版本选择在 `config/mod.rs:1407`：`MultiAgentV2→V2`，`Collab→V1`，否则 `Disabled`（`MultiAgentVersion` 枚举 `protocol/src/protocol.rs:2999`）。

**没有名为 "Task" 的工具**，也没有 Claude Code 式"发出去→返回一段文本→结束"的一次性 handoff。工具名就是动词：V2 提供 `spawn_agent / wait_agent / send_message / followup_task / interrupt_agent / list_agents`，都是直接 function-call，且被显式禁止在 `functions.exec`（code-mode）里调用（`config/mod.rs:252`）。

## 子 agent = 完整 Session，靠 AgentControl 统一控制

控制平面是 `AgentControl`（`agent/control.rs:94`），每个 Session 经 `SessionServices` 持有。设计要点：**一棵 root thread 树共享同一个 AgentControl 实例**（clone 给每个 sub-agent），因此 `AgentRegistry`（`registry.rs:22`）的作用域是"这棵树"，整棵树共享同一 `session_id`。它内部有：`state: AgentRegistry`（agent 树 + 全局计数）、`v2_residency: V2Residency`（LRU 常驻集）、`agent_execution_limiter`（V2 并发 turn 上限）。名额抢占用无锁 CAS（`registry.rs:289 try_increment_spawned`），`SpawnReservation` 是 RAII，未提交时 Drop 回滚。

**每个子 agent 都是一个完整的 CodexThread/Session**（`spawn_new_thread_with_source` / `fork_thread_with_source`），有自己的主循环、历史、rollout 文件、工具集——这是理解 Codex 编排的关键，不是轻量子上下文。spawn 主流程在 `control/spawn.rs:230 spawn_agent_internal`。

## 上下文如何隔离

三层：独立 thread + fork 时历史裁剪 + config 分层。

fork 三模式（V2 参数 `fork_turns`，`multi_agents_v2/spawn.rs:192`）：`"none"`=干净上下文、`"all"`（默认）=`FullHistory`、正整数=`LastNTurns(n)`。fork 时用 `keep_forked_rollout_item`（`spawn.rs:45`）过滤：只保留 system/developer/user 消息 + assistant 的 FinalAnswer，**丢弃所有工具调用/输出、reasoning、以及所有 inter-agent 通信**（父 agent 与其它 agent 的对话不会泄漏给子）。config 上，子从父 effective config 出发再叠 role layer（`role.rs:38 apply_role_to_config`），role 可锁定 model/reasoning/service_tier。共享的是文件系统/cwd/容器（`config/mod.rs:254` 明确"所有 agent 共享目录，edit 立即互相可见"）、exec_policy、环境快照、session_id；隔离的是对话历史、上下文窗口、工具记录、彼此的通信内容。

## 结果如何回传

**用邮箱 + inter-agent message 异步回传，不是函数返回值。** 每个 Session 有 `InputQueue`（`input_queue.rs:35`），核心是 `mailbox_pending_mails: Mutex<VecDeque<InterAgentCommunication>>` + `activity_tx: watch<Mailbox|Steer>`。`enqueue_mailbox_communication`（:72）压入并唤醒等待者；turn 开始时 `drain_mailbox_input_items`（:95）清空成 turn 输入。Op 层由 `handlers.rs:290 inter_agent_communication` 入邮箱，`trigger_turn` 为真才起 turn。

消息渲染给模型的格式（`protocol.rs:814 to_model_input_item`）：`Message Type: NEW_TASK|MESSAGE` + `Task name` + `Sender` + `Payload`（默认加密，`new_encrypted`）。

**V2 回传机制**：子 agent 每个 turn 结束监听自己的 `TurnComplete/TurnAborted`（`session/mod.rs:1818`），若自己是 ThreadSpawn 且状态 final，就 `forward_child_completion_to_parent`（`mod.rs:1862`）把 final answer 作为一条 `trigger_turn=false` 的 Result 消息塞进**父的邮箱**（父不被强制起 turn，等父下次 `wait_agent` 或下个 turn 消费）。completed 带 message、errored 截断到 900 tokens（`session_prefix.rs:27`）。**V1 回传机制**：`maybe_start_completion_watcher`（`control.rs:458`）后台 spawn 一个 watcher 轮询子状态，final 后 `inject_user_message_without_turn` 把通知注入父历史。

## 并行如何调度

三个层次：

1. **子 agent 数量上限**：V2 = `max_concurrent_threads_per_session(默认4) - 1` = 最多 3 个 sub-agent（`config/mod.rs:1428`，208）；V1/Disabled = `DEFAULT_AGENT_MAX_THREADS = Some(6)`（:207）。深度：`DEFAULT_AGENT_MAX_DEPTH = 1`（:268），V1 用它 gate 工具可见（`spec_plan.rs:343`），**V2 无深度限制**——鼓励扁平宽 fan-out。

2. **V2 两把锁**：`AgentExecutionLimiter`（`execution.rs:13`）用 AtomicUsize 限"同时在跑 turn"的子 agent 数（RAII guard）；`V2Residency`（`residency.rs`）是 VecDeque LRU，slot 满时卸载一个已完成/无活跃 turn/无待处理邮件的 resident 出内存（`is_unloadable`, :225），历史已落 rollout 可重新加载——让逻辑上很多 agent 在有限物理 slot 里滚动。

3. **wait_agent**：不返回内容，只等"邮箱有动静 / 被 steer / 超时"（`wait.rs:178`）。超时 min 10s / default 30s / max 1h（`config/mod.rs:209-211`）。工具描述反复强调"Call wait_agent very sparingly"——delegation 价值在并行不在同步 RPC。

4. **工具级并行**（`parallel.rs:131`）：一把 `RwLock<()>`，并行安全工具拿读锁（并发），不安全拿写锁（串行）；每个 tool call 独立 tokio::spawn + cancellation。主 agent 可在一个 turn 里连发多个 spawn_agent 实现一轮内 fan-out。

5. **agent_jobs**（`agent_jobs.rs:156`）：唯一阻塞式调度器，手写 poll-loop，常量 `DEFAULT_AGENT_JOB_CONCURRENCY=16 / MAX=64 / STATUS_POLL_INTERVAL=250ms / DEFAULT_AGENT_JOB_ITEM_TIMEOUT=30min`（:38），状态全落 SQLite 支持崩溃恢复，一行 CSV 一个 worker，worker 必须调 `report_agent_job_result` 恰好一次。

## 多 agent 通信

V2 是全双工 peer 网络，寻址用 `AgentPath`（形如 `/root/task1/task_3`）。`send_message`（trigger_turn=false，不打断对方）、`followup_task`（trigger_turn=true，派新活、不能对 root）、`interrupt_agent`（不能打断自己/root）、`list_agents`。两者共用 `message_tool.rs:60 handle_message_string_tool`，若对方被 LRU 卸载会 `ensure_v2_agent_loaded` 从 rollout 重载。通信是消息传递不是共享内存，大数据交换走共享文件系统。

## plan/TODO 很轻 + 编排智能在 prompt 里

`update_plan`（`plan.rs:62`）唯一副作用是 `send_event(PlanUpdate)`，纯 UI 展示，不驱动任何调度。真正的"宏观规划"完全靠 spawn_agent 工具描述里那一大段自然语言方法论（`multi_agents_spec.rs:711`：when to delegate、designing subtasks、parallel patterns）+ multi-agent mode（ExplicitRequestOnly/Proactive/Custom，`multi_agent_mode_instructions.rs`）来引导模型自己规划。编排智能在提示词，不在代码。角色系统：内置 default/explorer/worker（`role.rs:305`，awaiter 已注释），nickname 从 100 个科学家名字随机取（`agent_names.txt`）。

## 关键代码片段


```
// codex-rs/core/src/agent/control.rs:94 —— 控制平面句柄，一棵 root 树共享一个实例
pub(crate) struct AgentControl {
    session_id: SessionId,
    manager: Weak<ThreadManagerState>,
    state: Arc<AgentRegistry>,
    v2_residency: Arc<V2Residency>,
    agent_execution_limiter: Arc<AgentExecutionLimiter>,
    rollout_budget: Arc<RolloutBudget>,
}
```


```
// codex-rs/core/src/config/mod.rs:1428 —— 并发子 agent 上限：V2 = 4-1 = 3
pub(crate) fn effective_agent_max_threads(&self, multi_agent_version: MultiAgentVersion) -> Option<usize> {
    match multi_agent_version {
        MultiAgentVersion::V2 => Some(self.multi_agent_v2.max_concurrent_threads_per_session.saturating_sub(1)),
        MultiAgentVersion::Disabled | MultiAgentVersion::V1 => self.agent_max_threads.or(DEFAULT_AGENT_MAX_THREADS),
    }
}
// :207 DEFAULT_AGENT_MAX_THREADS = Some(6); :208 DEFAULT_MULTI_AGENT_V2_MAX_CONCURRENT_THREADS_PER_SESSION = 4; :268 DEFAULT_AGENT_MAX_DEPTH = 1
```


```
// codex-rs/core/src/session/mod.rs:1892 —— V2 子完成时把 final answer 作为 Result 消息投递回父邮箱（不触发 turn）
let communication = InterAgentCommunication::new(
    child_agent_path.clone(), parent_agent_path,
    Vec::new(), message, /*trigger_turn*/ false);
let context = AgentCommunicationContext::new(AgentCommunicationKind::Result, self.thread_id);
self.services.agent_control.send_inter_agent_communication(parent_thread_id, communication, context).await
```


```
// codex-rs/core/src/session/input_queue.rs:72 —— 邮箱：入队并唤醒等待者
pub(crate) async fn enqueue_mailbox_communication(&self, communication: InterAgentCommunication) {
    self.mailbox_pending_mails.lock().await.push_back(communication);
    self.activity_tx.send_replace(InputQueueActivity::Mailbox);
}
```


```
// codex-rs/core/src/tools/parallel.rs:131 —— 工具级并行门控：并行安全拿读锁，否则写锁串行
let _guard = if supports_parallel {
    Either::Left(lock.read().await)
} else {
    Either::Right(lock.write().await)
};
```


```
// codex-rs/core/src/tools/handlers/multi_agents_v2/message_tool.rs:12 —— send_message vs followup_task 只差是否触发 turn
pub(crate) enum MessageDeliveryMode { QueueOnly, TriggerTurn }
// QueueOnly -> trigger_turn:false (send_message); TriggerTurn -> trigger_turn:true (followup_task)
```


```
// codex-rs/core/src/tools/handlers/plan.rs:90 —— update_plan 唯一副作用：推一个 UI 事件，无调度语义
let args = parse_update_plan_arguments(&arguments)?;
session.send_event(turn.as_ref(), EventMsg::PlanUpdate(args)).await;
Ok(boxed_tool_output(PlanToolOutput)) // 返回固定串 "Plan updated"
```


```
// codex-rs/core/src/agent/control/spawn.rs:45 —— fork 时的历史裁剪：丢弃工具调用/reasoning/inter-agent 通信
match item {
    RolloutItem::ResponseItem(ResponseItem::Message { role, phase, .. }) => match role.as_str() {
        "system" | "developer" | "user" => true,
        "assistant" => *phase == Some(MessagePhase::FinalAnswer),
        _ => false,
    },
    RolloutItem::InterAgentCommunication(_) | RolloutItem::InterAgentCommunicationMetadata { .. } => false,
    // ... 所有 FunctionCall/Reasoning/ToolSearch 等 => false
}
```


```
// codex-rs/core/src/agent/control/execution.rs:109 —— 执行名额只对 V2 的 sub-agent 生效
fn is_execution_limited(multi_agent_version: MultiAgentVersion, session_source: &SessionSource) -> bool {
    multi_agent_version == MultiAgentVersion::V2 && matches!(session_source, SessionSource::SubAgent(_))
}
```

## 值得学习 / 出乎意料

1) V2 用 AgentPath 命名空间（/root/task1/task_3）把子 agent 组织成一棵可寻址的树，agent 之间可全双工互发消息、甚至互相 interrupt——这更像一个"agent 操作系统/进程表"而不是简单 fan-out。2) V2Residency 的 LRU 内存换出设计（residency.rs）：逻辑上可存在很多 sub-agent，物理上只常驻有限个，已完成/空闲的被 shutdown 卸载出内存但历史落 rollout 可按需 ensure_v2_agent_loaded 重载——用"分页"思路解决 agent 数量爆炸。3) inter-agent 消息默认加密内容（new_encrypted + with_encrypted schema），渲染给模型时是 "Message Type: NEW_TASK/MESSAGE/FINAL_ANSWER + Sender + Payload" 的信封格式，非常像邮件协议。4) spawn_agent 的工具描述本身就是一篇几百字的"委派方法论"（何时该本地做 vs 委派、如何设计 disjoint write-set 的子任务、并行模式），把编排智能完全写进提示词。5) nickname 用 100 个科学家/哲学家名字随机分配，用完一轮就变 "Newton the 2nd"（registry.rs:44 的序数后缀逻辑连 11th/12th/13th 特例都处理了）。6) 完成回传刻意用 trigger_turn=false，避免子完成打断父的本地工作——体现"delegation 是为并行不是为同步等待"的一贯设计哲学。

## 没做的事 / 缺口

1) 没有经典一次性 Task/handoff 工具——子 agent 是长活 peer，回传靠异步邮箱而非 RPC 返回值，架构与 Claude Code 的 Task 子 agent 完全不同。2) plan/TODO（update_plan）无编排能力，只是 UI 事件，不驱动执行也不与子 agent 联动；宏观规划全靠 prompt 里的自然语言方法论。3) 调度器很简单：除 agent_jobs 那个 250ms 轮询的手写 poll-loop 外，没有 DAG/依赖图/优先级队列，任务依赖靠模型自己在 prompt 引导下判断 blocker vs sidecar。4) 深度受限：V1 默认只允许 1 层子 agent，V2 无硬深度限制但受 4 个并发槽（含自己）强约束，本质鼓励扁平宽 fan-out 而非深递归树。5) 没有共享黑板/共享上下文机制，agent 间强隔离消息传递，跨 agent 共享状态实际落在文件系统上。6) V1/V2/agent_jobs 三套并存，multi_agents_spec.rs 里 _v1/_v2 成对大量重复，是典型新旧路径技术债。
