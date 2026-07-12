# Codex — Termination & Human Handoff（终止与人类介入）

> 本文所有路径以 `codex-rs/` 为根（绝对根：`/home/lsy/project_set/playground/WTFisHarness/codex-src/codex-rs/`）。
> 结论均指向真实源码行号。核心文件：`core/src/session/turn.rs`（2510 行，agent 主循环）、`core/src/tools/orchestrator.rs`（审批+沙箱重试）、`core/src/tools/approvals.rs`（审批裁决路由）、`core/src/session/mod.rs`（审批/提问的 channel 管道）、`core/src/tasks/mod.rs`（任务完成/中止）。

---

## 0. 一句话总览

Codex 的终止**不是靠迭代计数器**，而是靠一个布尔量 `needs_follow_up`：只要模型这一轮既没有发起工具调用、又没有 `end_turn:false` 信号、且输入队列没有排队消息，turn 循环就 `break`，发 `TurnComplete` 事件收工。人类介入有三条正交通道：**审批（approval）**（危险命令暂停等用户/Guardian 裁决）、**澄清提问（request_user_input）**（模型主动把问题抛给用户并阻塞等待）、**中断（Op::Interrupt / Abort）**（用户强行终止当前 turn）。

---

## 1. 三层循环与"结束"的判定点

侦察地图里的三层循环，终止判定分布如下：

- **Op 提交循环（事件泵）**：`core/src/session/handlers.rs:714 submission_loop()`，`:721 while let Ok(sub) = rx_sub.recv().await`。它永不"结束"（除非收到 `Op::Shutdown`，见 `:719-720` 注释）。它只负责分发 `Op`，把 `Op::UserInput` 变成一个 task，把 `Op::Interrupt`/`Op::ExecApproval` 等变成对当前 task 的控制信号。
- **Task 循环（一个用户任务=多个 turn）**：`core/src/tasks/regular.rs:73 loop {}`。每次调 `run_turn`，turn 返回后检查输入队列（`sess.input_queue.has_pending_input`），若为空则 `return Ok(last_agent_message)`（任务结束），否则清空 `next_input` 再转一圈（处理用户中途插话）。见 `regular.rs:73-89`。
- **★ Turn 循环（真正的 agent loop）**：`core/src/session/turn.rs:226 loop {}`。这是"调模型→跑工具→再调模型"的核心。**它的 break 条件就是本专题的主角**。

```rust
// core/src/session/turn.rs:373-417  —— turn 循环的终止分支
if !needs_follow_up {
    last_agent_message = sampling_request_last_agent_message;
    let stop_outcome = run_turn_stop_hooks(...).await;   // stop hook 可拦截
    if stop_outcome.should_block {
        // hook 要求继续 → 注入一条 prompt，continue
        ...
        stop_hook_active = true;
        continue;
    }
    ...
    if stop_outcome.should_stop {
        break;                                            // hook 要求停 → break
    }
    if run_legacy_after_agent_hook(...).await {
        return Ok(None);
    }
    break;                                                // ★ 正常收工
}
continue;                                                 // needs_follow_up=true → 再转一圈
```

---

## 2. 核心终止量：`needs_follow_up`

`needs_follow_up` 决定 turn 是继续还是结束。它由**两部分或起来**：

```rust
// core/src/session/turn.rs:305-320
let has_pending_input = sess.input_queue.has_pending_input(&sess.active_turn).await;
...
let needs_follow_up = model_needs_follow_up || has_pending_input;
let token_limit_reached = token_status.token_limit_reached;
```

- `model_needs_follow_up` = 模型这一轮是否"还需要继续"（来自 `SamplingRequestResult.needs_follow_up`）。
- `has_pending_input` = 用户在模型运行时通过 UI 排队了新消息（需要再来一轮把它喂给模型）。

### 2.1 `model_needs_follow_up` 的三个来源

`SamplingRequestResult` 定义在 `core/src/session/turn.rs:1354-1356`：

```rust
struct SamplingRequestResult {
    needs_follow_up: bool,
    last_agent_message: Option<String>,
}
```

在 `try_run_sampling_request()`（`turn.rs:1940`）消费模型流事件的 `loop`（`turn.rs:2003`）里被置位，三处：

1. **模型发起了工具调用** → 需要把工具输出回灌给模型：
   `turn.rs:2134 needs_follow_up |= output_result.needs_follow_up;`
   其中 `output_result.needs_follow_up` 在 `core/src/stream_events_utils.rs:356` 被设为 `true`（`ToolRouter::build_tool_call` 成功解析出一个 tool call 时），以及 `:412`（tool 请求需直接答复/被拒时）。

2. **模型显式声明"本轮未结束"**——即 `end_turn:false`（详见 §3）：
   `turn.rs:2298-2300`
   ```rust
   if let Some(false) = end_turn {
       needs_follow_up = true;
   }
   ```

3. **多 agent v2 的 mailbox 抢占**（子 agent 有邮件要投递）：
   `turn.rs:2136-2141`，`preempt_for_mailbox_mail && has_pending_mailbox_items` 时强制 `needs_follow_up: true` 并提前 break 出流。

### 2.2 "没有工具调用 + end_turn 非 false" = 终止

关键设计（`stream_events_utils.rs:359-391`）：当 `ToolRouter::build_tool_call` 返回 `Ok(None)`（不是工具调用，而是普通 assistant message / reasoning），`output.needs_follow_up` 保持默认 `false`。于是若整轮模型输出只有一条 assistant 消息、`Completed` 事件的 `end_turn` 又不是 `Some(false)`，`needs_follow_up` 就是 `false` → turn `break`。这正是文件顶部注释描述的语义（`turn.rs:129-142`）："If the model sends only an assistant message, we record it and consider the turn complete."

---

## 3. `end_turn` —— stop_reason 的等价物

Codex 没有 OpenAI Chat Completions 那种 `finish_reason: "stop"|"tool_calls"`；它用的是 Responses API 的 `response.completed` 事件上的一个可选字段 `end_turn`。

`ResponseEvent::Completed` 定义在 `codex-api/src/common.rs:90-96`：

```rust
// codex-rs/codex-api/src/common.rs:90-96
Completed {
    response_id: String,
    token_usage: Option<TokenUsage>,
    /// Did the model affirmatively end its turn? Some providers do not set this,
    /// so we rely on fallback logic when this is `None`.
    end_turn: Option<bool>,
},
```

SSE 解析在 `codex-api/src/sse/responses.rs:433-441`（`"response.completed"` 分支），从服务端 JSON 的 `end_turn` 字段直接读出：

```rust
// codex-rs/codex-api/src/sse/responses.rs:112-120
struct ResponseCompleted {
    id: String,
    #[serde(default)]
    usage: Option<ResponseCompletedUsage>,
    #[serde(default)]
    end_turn: Option<bool>,
}
```

**三态语义**（`turn.rs:2298`）：
- `Some(false)`：模型明确说"我还没说完，继续" → `needs_follow_up = true`。
- `Some(true)` / `None`：不强制续轮，落到 fallback 逻辑（即"有没有工具调用"）。注释在 `common.rs:93-94` 明说很多 provider 不设这个字段，所以 `None` 时靠 fallback。

另外，SSE 层还有一个终止相关的错误信号：`"response.incomplete"`（`responses.rs:422-431`）会被转成 `ApiError::Stream("Incomplete response returned, reason: ...")`，属于错误路径而非正常终止。若流在收到 `response.completed` 之前就关闭，`turn.rs:2031-2036` 直接 `break Err(CodexErr::Stream("stream closed before response.completed"))`。

---

## 4. 预算耗尽如何处理

Codex 有**两套"预算"**，处理方式完全不同：

### 4.1 上下文窗口预算 → 自动压缩（软限制，不终止）

这是最常见的"预算"。判定在 `core/src/session/context_window.rs:24 context_window_token_status()`，产出 `ContextWindowTokenStatus`（`context_window.rs:6-17`），关键字段 `token_limit_reached`：

```rust
// core/src/session/context_window.rs:65-71
let full_context_window_limit_reached =
    full_context_window_limit.is_some_and(|limit| active_context_tokens >= limit);
let token_limit_reached = auto_compact_scope_limit
    .is_some_and(|limit| auto_compact_scope_tokens >= limit)
    || full_context_window_limit_reached;
```

- `auto_compact_token_limit`：每个模型在 `models-manager/models.json` 里可配（如 `models.json:27` 当前多为 `null`），`null` 时退化为用 `context_window`（如 `models.json:25` 的 `372000`）作为硬边界。
- 两种统计口径由 `AutoCompactTokenLimitScope` 决定：`Total`（累计全部 token）或 `BodyAfterPrefix`（只算 prefix 之后的正文），见 `context_window.rs:30-56`。

**触发点在 turn 循环里**，共三处：
1. **pre-sampling**：`turn.rs:157 run_pre_sampling_compact()` → `:809 if token_status.token_limit_reached { run_auto_compact(...) }`（turn 开始前先压）。
2. **mid-turn**：`turn.rs:347-371`，当 `needs_follow_up && (take_new_context_window_request() || token_limit_reached)` 时调 `run_auto_compact(..., CompactionReason::ContextLimit, CompactionPhase::MidTurn)`，然后 `continue` 而**不是** break——压缩后继续同一 turn。
3. **模型主动**：`sess.take_new_context_window_request()`（`turn.rs:348`）——模型可以自己调 `new_context_window` 工具请求重置上下文。

注意 `turn.rs:346` 的一行注释直接点破设计哲学："as long as compaction works well in getting us way below the token limit, we shouldn't worry about being in an infinite loop." —— 即**用压缩代替硬性迭代上限来防死循环**。

`run_auto_compact`（`turn.rs:955`）内部会按 feature 选择不同压缩实现：`TokenBudget` → `compact_token_budget::run_inline_auto_compact_task`（`turn.rs:968`）；OpenAI 后端 → 远程压缩 v1/v2（`turn.rs:977-988`）；否则本地内联压缩。

### 4.2 会话 token 硬预算 → `SessionBudgetExceeded`（真终止）

这是给云任务/子 agent 用的一个**硬性 token 上限**（超了就报错终止，不压缩）。

- 计量：`core/src/rollout_budget.rs:44-52 record_usage()`——按 `sampling_token_weight`（输出 token 权重）+ `prefill_token_weight`（非缓存输入 token 权重）加权累计，`weighted_tokens_used >= config.limit_tokens` 时返回 `true`。
- 触发：`core/src/session/rollout_budget.rs:26-36`
  ```rust
  pub(crate) fn record_rollout_budget_usage(&self, usage: &TokenUsage) -> CodexResult<()> {
      if self.services.agent_control.rollout_budget().record_usage(usage) {
          return Err(CodexErr::SessionBudgetExceeded);
      }
      Ok(())
  }
  ```
- 调用点在 `Completed` 事件处理里：`turn.rs:2290-2297`，`record_token_usage_info` 内部触发预算检查，返回 `Err` 则 `break Err(err)`，逐层冒泡出 turn 循环，最终在 `turn.rs:446-456` 作为 `EventMsg::Error` 发给用户，turn `break`。
- 还有一层"临近预算"的软提醒：`rollout_budget.rs:54-78 pending_reminder()` 会在剩余 token 跌破 `reminder_at_remaining_tokens` 阈值时，往对话里注入一条 `RolloutBudgetContext` 提醒（`session/rollout_budget.rs:8-23 maybe_record_reminder`，在 turn 循环 `turn.rs:241` 每轮开头调用）。
- 对应的 abort reason 是 `TurnAbortReason::BudgetLimited`（`protocol/src/protocol.rs:4139`），主要在 TUI（`tui/src/chatwidget/turn_runtime.rs`）和子 agent 状态（`core/src/agent/status.rs`）里呈现。

---

## 5. 中断 / Abort（用户强行终止）

### 5.1 触发路径

- 用户发 `Op::Interrupt`（`handlers.rs:726-729`）→ `interrupt(&sess)`（`handlers.rs:63`）→ `sess.interrupt_task()`（`session/mod.rs:3950`）：
  ```rust
  // core/src/session/mod.rs:3950-3957
  pub async fn interrupt_task(self: &Arc<Self>) {
      info!("interrupt received: abort current task, if any");
      let had_active_turn = self.active_turn.lock().await.is_some();
      self.abort_all_tasks(TurnAbortReason::Interrupted).await;
      if !had_active_turn { self.cancel_mcp_startup().await; }
  }
  ```
- `abort_all_tasks`（`tasks/mod.rs:492`）取出 active turn 的 task，调 `handle_task_abort`，发 turn abort 生命周期事件，**清空 pending 输入**（`:515 input_queue.clear_pending`），并在 `Interrupted` 时尝试 `maybe_start_turn_for_pending_work`（`:517-519`）。

### 5.2 取消机制：CancellationToken

turn 循环里所有 await 都挂在一棵 `CancellationToken` 树上（`run_turn` 参数 `cancellation_token: CancellationToken`，`turn.rs:149`；每次采样用 `child_token()`，`turn.rs:293`）。流消费处 `turn.rs:2018-2026` 用 `.or_cancel(&cancellation_token)`，取消时 `break Err(CodexErr::TurnAborted)`。`CodexErr::TurnAborted` 在多处被特判为"直接向上返回、不当普通错误处理"（`turn.rs:158-160`、`:361-363`、`:420-422`）。

### 5.3 四种中止原因

`protocol/src/protocol.rs:4133-4140`：

```rust
pub enum TurnAbortReason {
    Interrupted,     // 用户 Ctrl-C / Op::Interrupt / 审批时选 Abort
    Replaced,        // 新任务替换旧任务（tasks/mod.rs:320 abort_all_tasks(Replaced)）
    ReviewEnded,     // review 模式结束
    BudgetLimited,   // 会话 token 硬预算耗尽
}
```

### 5.4 收尾：TurnComplete vs TurnAborted

任务跑完后统一走 `core/src/tasks/mod.rs:563 on_task_finished()`，根据结果二选一发事件（`tasks/mod.rs:754-782`）：

```rust
// core/src/tasks/mod.rs:568-575
let (last_agent_message, abort_reason) = match task_result {
    Ok(last_agent_message) => (last_agent_message, None),
    Err(CodexErr::TurnAborted) => (None, Some(TurnAbortReason::Interrupted)),
    Err(err) => { warn!(%err, "session task returned an unexpected error"); (None, None) }
};
```
- `abort_reason = Some(_)` → `EventMsg::TurnAborted(TurnAbortedEvent{...})`（`tasks/mod.rs:757-763`）。
- 否则 → `EventMsg::TurnComplete(TurnCompleteEvent{ last_agent_message, error, ... })`（`tasks/mod.rs:772-780`）。这是"正常结束"的对外信号。

---

## 6. 审批（Approval）流程

### 6.1 策略枚举 `AskForApproval`

`protocol/src/protocol.rs:914-938`：

```rust
pub enum AskForApproval {
    UnlessTrusted,             // "untrusted"：只有 is_safe_command() 认定的只读命令自动放行，其余全部问用户
    #[default] OnRequest,      // 默认：由模型决定何时请求审批（别名 "on-failure"）
    Granular(GranularApprovalConfig),  // 细粒度开关：每类审批可单独 allow/自动拒绝
    Never,                     // 从不问用户；失败直接回给模型，绝不升级
}
```

### 6.2 每个工具调用要不要审批：`ExecApprovalRequirement`

`core/src/tools/sandboxing.rs:157-176` 定义三态：

```rust
pub(crate) enum ExecApprovalRequirement {
    Skip { bypass_sandbox: bool, proposed_execpolicy_amendment: Option<ExecPolicyAmendment> },
    NeedsApproval { reason: Option<String>, proposed_execpolicy_amendment: Option<ExecPolicyAmendment> },
    Forbidden { reason: String },
}
```

默认判定 `default_exec_approval_requirement()`（`sandboxing.rs:199-235`）：

```rust
let needs_approval = match policy {
    AskForApproval::Never => false,
    AskForApproval::OnRequest | AskForApproval::Granular(_) =>
        matches!(file_system_sandbox_policy.kind, FileSystemSandboxKind::Restricted),
    AskForApproval::UnlessTrusted => true,
};
```
- `Never` → 永不审批。
- `OnRequest`/`Granular` → 仅当文件系统被限制（`Restricted`）时才需审批；若沙箱是可写的（workspace-write / full-access），则默认 `Skip`。
- `UnlessTrusted` → 一律审批。
- `Granular` 且关闭了 `sandbox_approval` 开关 → 直接 `Forbidden`（自动拒绝，`sandboxing.rs:221-223`）。

### 6.3 什么操作触发询问

三类动作会走审批（`ApprovalAction`，`approvals.rs:29-56`）：`Shell`（shell 命令）、`ExecCommand`（execve 拦截的子命令）、`ApplyPatch`（改文件）。触发时机有两个：
1. **执行前**：`ExecApprovalRequirement::NeedsApproval` 时，orchestrator `orchestrator.rs:193-216` 先问。
2. **沙箱失败后升级重试前**（§6.5）：命令在沙箱里 `Denied` 且工具 `escalate_on_failure()`，则询问"是否脱离沙箱重跑"。

模型也能**主动请求升级**：shell 工具的 `sandbox_permissions: "require_escalated"` + `justification`（`shell_spec.rs:302-320`）。提示词明确教模型怎么做（`prompts/templates/permissions/approval_policy/on_request.md:24-42`）："To request approval... Provide the `sandbox_permissions` parameter with `require_escalated`, include a short question in `justification`..."。`Never` 策略下则告知模型"Do not provide the `sandbox_permissions` for any reason, commands will be rejected"（`.../never.md:1`）。

### 6.4 审批裁决路由：`resolve_tool_apporval`

注意函数名拼写就是 `apporval`。`approvals.rs:180-263`。裁决来源三选一（`ApprovalResolutionSource`，`approvals.rs:156-161`）：

1. **Hook**（`approvals.rs:192-221`）：先跑 `run_permission_request_hooks`，hook 可直接 `Allow` / `Deny{message}`，短路整个流程。
2. **Guardian**（LLM 审批，`approvals.rs:224-253`）：当 `ApprovalReviewer::Guardian` 时，把动作打包成 `GuardianApprovalRequest`，交给一个 LLM reviewer 裁决（`review_approval_request`）。路由条件 `guardian/review.rs:173-181`：`OnRequest|Granular` 策略 且 `approvals_reviewer == ApprovalsReviewer::AutoReview`。Guardian 的策略提示词在 `core/src/guardian/policy.md`。
3. **User**（`approvals.rs:254-258`）：`tool.start_approval_async(req, ctx)` 向 UI 发审批请求并阻塞等待用户点选。

### 6.5 orchestrator 双阶段执行 + 沙箱失败升级

`core/src/tools/orchestrator.rs:137 ToolOrchestrator::run()` 是完整编排：

- **阶段 1 审批**（`orchestrator.rs:152-217`）：按 `ExecApprovalRequirement` 决定 Skip/问/Forbidden。`Forbidden` → 立即 `Err(ToolError::Rejected(reason))`（`orchestrator.rs:190-192`）。
- **阶段 2 首次执行**（`orchestrator.rs:219-284`）：在选定的沙箱里跑（`select_initial` 选沙箱类型）。
- **阶段 3 沙箱 Denied 后升级重试**（`orchestrator.rs:294-491`）：命中 `SandboxErr::Denied` 且工具 `escalate_on_failure()` 为真时，构造 `retry_reason`（`orchestrator.rs:374-382`，如 `"command failed; retry without sandbox?"`，`orchestrator.rs:517-521`），**再问一次审批**（`orchestrator.rs:389-413`，`permission_request_run_id = "{call_id}:retry"`），批准后在无沙箱下重跑（`orchestrator.rs:458-490`）。若策略是 `Never`/`OnRequest` 且不满足网络提示条件，则不重试，直接把简洁的沙箱拒绝返回给模型（`orchestrator.rs:333-360`）。

### 6.6 审批的请求/响应管道（oneshot channel）

审批是**跨异步任务的问答**：工具执行线程发事件+挂起等待，submission_loop 收到用户回复后唤醒。

发送+挂起（`core/src/session/mod.rs:2171 request_command_approval()`）：

```rust
// core/src/session/mod.rs:2190-2200, 2226-2243（节选）
let (tx_approve, rx_approve) = oneshot::channel();
// 把 tx_approve 存进 active turn 的 pending_approvals map（key = call_id 或 approval_id）
{ let mut ts = at.turn_state.lock().await; ts.insert_pending_approval(effective_approval_id.clone(), tx_approve) };
...
let event = EventMsg::ExecApprovalRequest(ExecApprovalRequestEvent { call_id, ..., available_decisions, parsed_cmd });
self.send_event(turn_context, event).await;
rx_approve.await.unwrap_or(ReviewDecision::Abort)   // ★ 阻塞等待；channel 被 drop 则默认 Abort
```
关键：**若等待期间 turn 被中断（pending 被清空、tx_approve 被 drop），`rx_approve.await` 得到 `Err`，`unwrap_or(ReviewDecision::Abort)` 兜底为 Abort**（`mod.rs:2243`）。`request_patch_approval`（`mod.rs:2250`）同理。

用户回复经 `Op::ExecApproval`（`handlers.rs:782-789`）→ `exec_approval()`（`handlers.rs:376-415`）→ 按裁决分流（见 §6.7）→ `sess.notify_approval(&approval_id, decision)`（`mod.rs:2746-2765`），从 map 里取出 `tx_approve` 并 `send(decision)` 唤醒等待方。

### 6.7 用户拒绝后发生什么（Denied vs Abort 的关键区别）

用户的裁决 `ReviewDecision`（`protocol/src/protocol.rs:4036-4068`）：`Approved` / `ApprovedExecpolicyAmendment` / `ApprovedForSession` / `NetworkPolicyAmendment` / `Denied` / `TimedOut` / `Abort`。

在 `exec_approval` 里分两路（`handlers.rs:409-414`）：

```rust
match decision {
    ReviewDecision::Abort => { sess.interrupt_task().await; }   // ★ 终止整个 turn
    other => sess.notify_approval(&approval_id, other).await,   // 其它都回灌给工具
}
```

- **选 `Abort`** → `interrupt_task()` → 整个 turn 以 `TurnAbortReason::Interrupted` 中止，模型停手等用户下一条指令。语义见枚举注释 `protocol.rs:4065-4067`："denied this command and the agent should not do anything until the user's next command."
- **选 `Denied`（普通拒绝）** → `notify_approval` 把 `Denied` 送回 → `resolve_tool_apporval` 经 `normalize_user_rejection`（`approvals.rs:291-307`）把 `Denied` 变成 `rejection = Some("rejected by user")` → `into_tool_result()` 返回 `Err(ToolError::Rejected("rejected by user"))`（`approvals.rs:170-178`）。这个 `ToolError::Rejected` 在 `core/src/tools/events.rs:405-431` 被规范化成模型可读的一句话：

```rust
// core/src/tools/events.rs:415-429
let normalized = if msg == "rejected by user" {
    match self {
        Self::Shell { .. } | Self::UnifiedExec { .. } => "exec command rejected by user".to_string(),
        Self::ApplyPatch { .. } => "patch rejected by user".to_string(),
    }
} else { msg };
...
let result = Err(FunctionCallError::RespondToModel(normalized));
```
`FunctionCallError::RespondToModel` 会作为一条 `FunctionCallOutput` 写回对话历史（`stream_events_utils.rs:392-413`，同时 `output.needs_follow_up = true`），于是 **turn 不结束，模型看到"被用户拒绝"这条工具输出，可以换个思路继续**。这正是 `Denied` 枚举注释所说（`protocol.rs:4057-4060`）："agent should not execute it, but it should continue the session and try something else."

- **`TimedOut`**（Guardian/自动审批超时）→ 也归入拒绝，`rejection = Some("approval request timed out")`（`approvals.rs:303`）。

### 6.8 "本会话一直允许"：审批缓存

`ApprovedForSession` 会被缓存，后续同类命令免问：`core/src/tools/sandboxing.rs:42-64 ApprovalStore`（`HashMap<String, ReviewDecision>`，key 是序列化后的审批键）+ `with_cached_approval()`（`sandboxing.rs:72-118`）——若所有 key 都已 `ApprovedForSession` 就直接返回不再弹窗（`sandboxing.rs:89-97`），用户批准后把每个 key 都写进缓存（`sandboxing.rs:110-115`）。apply_patch 一次可能改多文件，故用 `Vec<key>`。另外 `ApprovedExecpolicyAmendment` 会把审批固化成一条 execpolicy 规则持久化（`handlers.rs:382-408`）。

---

## 7. 澄清提问（Clarification）：`request_user_input` 工具

Codex **把"向用户提问"实现成一个普通工具**，模型自己决定何时调用。

- **工具 schema**：`core/src/tools/handlers/request_user_input_spec.rs:12-92`。工具名 `request_user_input`（`:8`）。参数结构：`questions`（1~3 个，每个有 `id`/`header`(≤12 字符)/`question`(单句)/`options`(2~3 个互斥选项，推荐项排第一并加 "(Recommended)" 后缀)），外加可选的 `autoResolutionMs`。
- **auto-resolution 窗口**：`MIN_AUTO_RESOLUTION_MS = 60_000`、`MAX_AUTO_RESOLUTION_MS = 240_000`（`request_user_input_spec.rs:9-10`），即 60s~240s，会被 `clamp` 到区间内（`:123-133`）。语义（`:71-73` 描述）：只在"问题有用但非阻塞、用户不答也能凭最佳判断继续"时设置；必须要用户回答才能继续时**省略**该字段（省略即无限等待）。
- **约束**：只有 root thread 能用（子 agent 不行，`request_user_input.rs:59-63`）；只在特定协作模式（如 plan 模式）可用，否则返回 `request_user_input is unavailable in {mode} mode`（`request_user_input_spec.rs:94-106`）；每个问题必须有非空 options，否则报错（`:108-117`）；`is_other=true` 强制客户端自动加一个自由文本的 "Other" 选项（`:119-121`）。

- **执行 = 阻塞等待**（`request_user_input.rs:73-80`）：
  ```rust
  let response = session.request_user_input(turn.as_ref(), call_id, args).await
      .ok_or_else(|| FunctionCallError::RespondToModel(
          format!("{REQUEST_USER_INPUT_TOOL_NAME} was cancelled before receiving a response")))?;
  ```
  因为它是个工具调用，`needs_follow_up=true`，turn 不会结束；工具 future 在 `in_flight` 里被 await，实际就卡在下面这个 oneshot 上。

- **管道**（和审批同构，`core/src/session/mod.rs:2499-2534 request_user_input()`）：
  ```rust
  let (tx_response, rx_response) = oneshot::channel();
  { let mut ts = at.turn_state.lock().await; ts.insert_pending_user_input(sub_id, tx_response) };
  let event = EventMsg::RequestUserInput(RequestUserInputEvent { call_id, turn_id, questions, auto_resolution_ms });
  turn_context.turn_metadata_state.mark_user_input_requested_during_turn();
  self.send_event(turn_context, event).await;
  rx_response.await.ok()      // 阻塞等待；被 drop 则返回 None → 工具报 "was cancelled"
  ```
  用户答复走 `Op::UserInputAnswer`（`handlers.rs:794-797`）→ `request_user_input_response()`（`handlers.rs:426-432`）→ `notify_user_input_response()`（`mod.rs:2540-2563`）从 map 取出 `tx_response` 并 `send(response)` 唤醒。答复被序列化成 JSON 作为工具输出回给模型（`request_user_input.rs:82-91`），模型据此继续。

- **与"审批"的区别**：审批是系统在危险操作前**强制**弹出的（用户只能选预设的 ReviewDecision）；`request_user_input` 是模型**主动**发起的开放式选择题（用户从模型给的选项里选，或走 Other 自由输入）。两者用的是同一套 oneshot pending-map 机制，但存在 turn_state 的不同 map 里（`pending_approvals` vs `pending_user_input`）。

---

## 8. 这个项目在"终止/介入"上做得重 / 轻 / 没做的地方

**做得很重（超出一般 agent 框架）：**
- 审批不止"问用户"，还有 **Guardian（用另一个 LLM 当审批官）** 这条完整支线（`core/src/guardian/`，策略在 `guardian/policy.md`），以及 **hook 审批**（可用外部脚本自动 Allow/Deny）。三级 reviewer（Hook→Guardian→User）串在 `resolve_tool_apporval` 里。
- 沙箱失败后的**二次审批升级重试**（阶段 3），把"命令因沙箱失败"和"用户批准脱沙箱重跑"编织进同一条 orchestrator 流程。
- 审批缓存（ApprovedForSession）+ execpolicy 持久化 amendment + 网络策略 amendment，粒度极细。
- `end_turn` 三态 + fallback，对"provider 不给 stop 信号"做了防御。

**做得轻 / 显式不做：**
- **没有硬性迭代上限**。`core/src/session/turn.rs:226 loop {}` 和 `core/src/tasks/regular.rs:73 loop {}` 都没有 `max_turns` / `max_iterations` / 步数计数器（grep 全为空）。防死循环完全依赖"上下文压缩会把 token 压到限值以下"这一假设（`turn.rs:346` 注释明说）。真正的硬闸只有会话级 token 预算 `SessionBudgetExceeded`（且默认多数模型 `auto_compact_token_limit: null`，靠 context_window 兜底）。
- `request_user_input` **只对 root thread、且只在特定协作模式开放**——不是随时能用的通用能力。
- `ToolError::Rejected` 目前**混用**于"用户拒绝"和"运行时/setup 失败"两种语义，代码里有 TODO 说要拆出专门的 user-declined 变体（`tools/events.rs:409-414`）。

---

## 9. 关键调用链速查

```
用户 Ctrl-C
  Op::Interrupt → handlers.rs:726 interrupt() → mod.rs:3950 interrupt_task()
    → tasks/mod.rs:492 abort_all_tasks(Interrupted) → 发 TurnAborted

模型请求危险命令（OnRequest, 沙箱 Restricted）
  turn 循环 → tool_future → orchestrator.rs:137 run()
    → :193 NeedsApproval → approvals.rs:180 resolve_tool_apporval()
      → User: mod.rs:2171 request_command_approval() 发 ExecApprovalRequest，挂 rx_approve
  用户点 Deny → Op::ExecApproval → handlers.rs:409 → notify_approval() 唤醒
    → Denied → ToolError::Rejected → events.rs:405 → RespondToModel("exec command rejected by user")
    → stream_events_utils.rs:412 needs_follow_up=true → turn 继续，模型换招

模型调 request_user_input
  handlers/request_user_input.rs:73 → mod.rs:2499 request_user_input() 发 RequestUserInput，挂 rx_response
  用户答 → Op::UserInputAnswer → handlers.rs:794 → notify_user_input_response() 唤醒 → JSON 回给模型

正常结束
  Completed{end_turn≠Some(false)} 且无 tool call 且无 pending input
    → needs_follow_up=false → turn.rs:416 break
    → tasks/mod.rs:772 发 TurnComplete{last_agent_message}
```
