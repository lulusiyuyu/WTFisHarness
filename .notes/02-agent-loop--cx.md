# Codex (OpenAI, Rust) — Agent Loop 专题深挖

> 所有路径相对 `/home/lsy/project_set/playground/WTFisHarness/codex-src`
> 绝对路径 = `<repo>/codex-rs/...`

---

## 0. 一句话结论

Codex 的 agent loop 是**四层嵌套循环**，真正的 "模型↔工具" 主循环是 `core/src/session/turn.rs:226` 的 `loop {}`。它是**全流式（streaming）**的——工具调用在模型流还在吐字的时候就已经 `tokio::spawn` 出去开始跑了，不等 `response.completed`。并发工具调用由一把 `RwLock<()>` 闸门控制：声明 `supports_parallel_tool_calls()==true` 的工具拿**读锁**（可并发），其余全部拿**写锁**（独占）。循环状态机没有显式的 `enum State`，而是由 `needs_follow_up` / `token_limit_reached` / `stop_outcome` 三个布尔量隐式驱动。

---

## 1. 四层循环全景

| 层 | 位置 | 循环体 | 一次迭代 = |
|---|---|---|---|
| ① Op 提交循环（事件泵） | `core/src/session/handlers.rs:714` `submission_loop()` | `:721 while let Ok(sub) = rx_sub.recv().await` | 处理一个 `Op`（UserInput / Interrupt / Compact / ExecApproval …） |
| ② Task 循环（一个用户任务 = N 个 turn） | `core/src/tasks/regular.rs:73` | `loop {}` | 跑一遍 `run_turn`，若 `input_queue` 还有排队输入就再转一圈 |
| ③ **Turn 循环（★ 真正的 agent loop）** | `core/src/session/turn.rs:226` | `loop {}` | 一次「构造 prompt → 采样 → 跑工具 → 判断是否继续」 |
| ④ 重试循环 | `core/src/session/turn.rs:1144` | `loop {}` in `run_sampling_request` | 一次 HTTP/WS 请求尝试 |
| ⑤ 流事件循环 | `core/src/session/turn.rs:2003` | `loop {}` in `try_run_sampling_request` | 消费一个 SSE/WS `ResponseEvent` |

注意 ③ 和 ⑤ 是**两个不同的 loop**：③ 是"回合"级（每转一圈 = 一次完整的模型请求 + 工具执行），⑤ 是"事件"级（每转一圈 = 一个流事件）。

---

## 2. 入口：Op 提交循环（事件泵）

`core/src/session/handlers.rs:714`：

```rust
// codex-rs/core/src/session/handlers.rs:714
pub(super) async fn submission_loop(
    sess: Arc<Session>,
    config: Arc<Config>,
    rx_sub: Receiver<Submission>,
) {
    // To break out of this loop, send Op::Shutdown.
    let mut shutdown_received = false;
    while let Ok(sub) = rx_sub.recv().await {
        debug!(?sub, "Submission");
        let dispatch_span = submission_dispatch_span(&sub);
        let should_exit = async {
            match sub.op.clone() {
                Op::Interrupt => { interrupt(&sess).await; false }
                ...
                Op::UserInput { .. } => {
                    user_input_or_turn(&sess, sub.id.clone(), sub.op, sub.client_user_message_id).await;
                    false
                }
                ...
                Op::Shutdown => shutdown(&sess, sub.id.clone()).await,
                _ => false, // Ignore unknown ops; enum is non_exhaustive to allow extensions.
            }
        }.instrument(dispatch_span).await;
        if should_exit { shutdown_received = true; break; }
    }
    ...
    debug!("Agent loop exited");
}
```
`core/src/session/handlers.rs:714-872`

**关键分支：新 turn vs. steering（插话）** —— `core/src/session/handlers.rs:194 user_input_or_turn_inner()`：

```rust
// codex-rs/core/src/session/handlers.rs:231
    match sess
        .steer_input(items.clone(), additional_context.clone(),
                     /*expected_turn_id*/ None, client_user_message_id.clone(),
                     responsesapi_client_metadata.clone())
        .await
    {
        Ok(_) => {                       // 有活跃 turn → 塞进 input_queue，不新建 task
            current_context.session_telemetry.user_prompt(&items);
        }
        Err(SteerInputError::NoActiveTurn(items)) => {   // 空闲 → 新建 RegularTask
            ...
            sess.spawn_task(Arc::clone(&current_context), task_input,
                            crate::tasks::RegularTask::new()).await;
        }
        ...
    }
```
`core/src/session/handlers.rs:231-285`

也就是说：**用户在模型跑的时候打字，不会打断 turn，而是入队**，等下一次 turn 迭代顶部被 drain 出来（见 §4.1）。

---

## 3. Task 层：SessionTask trait + 生命周期状态机

### 3.1 trait 定义

```rust
// codex-rs/core/src/tasks/mod.rs:214
pub(crate) trait SessionTask: Send + Sync + 'static {
    fn kind(&self) -> TaskKind;
    fn span_name(&self) -> &'static str;
    fn run(
        self: Arc<Self>,
        session: Arc<SessionTaskContext>,
        ctx: Arc<TurnContext>,
        input: Vec<TurnInput>,
        cancellation_token: CancellationToken,
    ) -> impl std::future::Future<Output = SessionTaskResult> + Send;
    fn abort(&self, session: Arc<SessionTaskContext>, ctx: Arc<TurnContext>)
        -> impl std::future::Future<Output = ()> + Send { async move { let _ = (session, ctx); } }
}
```
`core/src/tasks/mod.rs:214-254`

`TaskKind` 只有三种（`core/src/state/turn.rs:66`）：
```rust
pub(crate) enum TaskKind { Regular, Review, Compact }
```
（另有 `UserShellCommandTask`，复用 `TaskKind::Regular`。）

### 3.2 一个 Session 同时只能有一个 Task

```rust
// codex-rs/core/src/tasks/mod.rs:314
pub async fn spawn_task<T: SessionTask>(
    self: &Arc<Self>, turn_context: Arc<TurnContext>, input: Vec<TurnInput>, task: T,
) {
    self.abort_all_tasks(TurnAbortReason::Replaced).await;   // ← 先杀旧的
    self.clear_connector_selection().await;
    self.start_task(turn_context, input, task).await;
}
```
`core/src/tasks/mod.rs:314-323`

`start_task()` (`:325`) 做的事：
1. `:335` `turn_timing_state.mark_turn_started()`
2. `:344` 建 `CancellationToken` + `:345` `Notify`（done 信号）
3. `:353` 把之前排队的 pending input 挪进本 turn 的 `turn_state`
4. `:364` `emit_turn_start_lifecycle`
5. `:401` `tokio::spawn` 跑 `task.run(...)`；完成后 `:414` `flush_rollout()` → `:428` `on_task_finished()`
6. `:439-450` 把 `RunningTask` 存进 `ActiveTurn.task`

`RunningTask`（`core/src/state/turn.rs:72`）：
```rust
pub(crate) struct RunningTask {
    pub(crate) done: Arc<Notify>,
    pub(crate) kind: TaskKind,
    pub(crate) task: Arc<dyn AnySessionTask>,
    pub(crate) cancellation_token: CancellationToken,
    pub(crate) handle: AbortOnDropHandle<()>,
    pub(crate) turn_context: Arc<TurnContext>,
    pub(crate) turn_extension_data: Arc<ExtensionData>,
    pub(crate) _agent_execution_guard: Option<AgentExecutionGuard>,
    pub(crate) _timer: Option<codex_otel::Timer>,
}
```

### 3.3 Task 生命周期状态机（**这是唯一显式的状态机**）

```
        spawn_task
            │  abort_all_tasks(Replaced)
            ▼
   ┌── ActiveTurn { task: Some(RunningTask) } ──┐
   │            (Running)                        │
   │                                             │
   │  Ok(msg)          Err(TurnAborted)     cancel_token.cancel()
   │     │                   │                   │
   ▼     ▼                   ▼                   ▼
on_task_finished       on_task_finished    handle_task_abort
  → TurnComplete         → TurnAborted       → TurnAborted
     event                  event                event
   │                                             │
   └──────────► ActiveTurn = None (Idle) ◄──────┘
                       │
                       ▼
             maybe_start_turn_for_pending_work()   ← 如果 mailbox 里还有 trigger_turn 的信件
```

- `on_task_finished` 在 `core/src/tasks/mod.rs:563`；三种 result 映射：
  ```rust
  // codex-rs/core/src/tasks/mod.rs:568
  let (last_agent_message, abort_reason) = match task_result {
      Ok(last_agent_message) => (last_agent_message, None),
      Err(CodexErr::TurnAborted) => (None, Some(TurnAbortReason::Interrupted)),
      Err(err) => { warn!(%err, "session task returned an unexpected error"); (None, None) }
  };
  ```
- `handle_task_abort` 在 `core/src/tasks/mod.rs:834`，**优雅中断超时是 100ms**：
  ```rust
  // codex-rs/core/src/tasks/mod.rs:67
  const GRACEFULL_INTERRUPTION_TIMEOUT_MS: u64 = 100;
  ```
  ```rust
  // codex-rs/core/src/tasks/mod.rs:847
  select! {
      _ = task.done.notified() => {},
      _ = tokio::time::sleep(Duration::from_millis(GRACEFULL_INTERRUPTION_TIMEOUT_MS)) => {
          warn!("task {sub_id} didn't complete gracefully after {}ms", GRACEFULL_INTERRUPTION_TIMEOUT_MS);
      }
  }
  task.handle.abort();
  ```
  中断后还会往 history 里塞一条"turn 被打断"的 marker（`core/src/tasks/mod.rs:865-883`，内容来自 `interrupted_turn_history_marker()` @ `:97`），并强制 `flush_rollout()` 再发 `TurnAborted`。

### 3.4 Task 循环（RegularTask）

```rust
// codex-rs/core/src/tasks/regular.rs:73
        loop {
            let last_agent_message = run_turn(
                Arc::clone(&sess), Arc::clone(&ctx), Arc::clone(&turn_extension_data),
                next_input, prewarmed_client_session.take(),
                cancellation_token.child_token(),
            ).instrument(run_turn_span.clone()).await?;
            if !sess.input_queue.has_pending_input(&sess.active_turn).await {
                return Ok(last_agent_message);
            }
            next_input = Vec::new();
        }
```
`core/src/tasks/regular.rs:73-88`

---

## 4. ★ 主循环：`run_turn()`

签名：
```rust
// codex-rs/core/src/session/turn.rs:143
pub(crate) async fn run_turn(
    sess: Arc<Session>,
    turn_context: Arc<TurnContext>,
    turn_extension_data: Arc<codex_extension_api::ExtensionData>,
    input: Vec<TurnInput>,
    prewarmed_client_session: Option<ModelClientSession>,
    cancellation_token: CancellationToken,
) -> CodexResult<Option<String>>
```

### 4.0 循环前的准备（turn.rs:151-225）

| 行 | 干什么 |
|---|---|
| `:151` | 拿/建 `ModelClientSession`（turn 作用域，缓存 WS 连接 + sticky routing，**跨重试复用**） |
| `:157` | `run_pre_sampling_compact()` —— 采样前压缩（模型切换 / comp_hash 变了 / token 超限） |
| `:169` | `capture_step_context()` —— 冻结这一步的环境/MCP 快照 |
| `:171-174` | `tokio::join!` 并发：记录 context updates + 算 git diff roots |
| `:176` | `build_skills_and_plugins()` —— 解析 `@skill` / `plugin://` mention，产出注入 items |
| `:187` | `run_pending_session_start_hooks()` |
| `:191` | `run_hooks_and_record_inputs()` —— PreUserInput hook 可以 **block** 输入 |
| `:203-206` | 把 skill/plugin 注入 item 写进 history |
| `:214` | 建 `TurnDiffTracker`（整个 turn 共享，用来算 unified diff） |

### 4.1 循环体逐行（turn.rs:226-458）

```rust
// codex-rs/core/src/session/turn.rs:226
    let mut next_step_context = Some(first_step_context);
    loop {
        // ① 排空 pending input（用户中途插的话）
        let pending_input = if can_drain_pending_input {
            sess.input_queue.get_pending_input(&sess.active_turn).await
        } else {
            Vec::new()
        };

        if run_hooks_and_record_inputs(&sess, &turn_context, &pending_input).await {
            break;      // hook 把输入全 block 了 → 结束 turn
        }

        // ② 周期性提醒（rollout budget / 当前时间）
        let window_id = sess.current_window_id().await;
        super::rollout_budget::maybe_record_reminder(sess.as_ref(), turn_context.as_ref(), &window_id).await;

        // ③ 冻结这一步的 step context（context / 工具集 / 工具调用 共用同一份视图）
        let step_context = match next_step_context.take() {
            Some(step_context) => step_context,
            None => sess.capture_step_context(Arc::clone(&turn_context)).await,
        };
        let sampling_request_result: CodexResult<_> = async {
            super::time_reminder::maybe_record_current_time_reminder(...).await?;
            if turn_context.config.features.enabled(Feature::DeferredExecutor) {
                world_state = sess.record_step_world_state_if_changed(&world_state, step_context.as_ref()).await;
            }
            // ④ 从 history 构造模型输入
            let sampling_request_input: Vec<ResponseItem> = async {
                sess.clone_history().await
                    .for_prompt(&turn_context.model_info.input_modalities)
            }.instrument(trace_span!("run_turn.prepare_sampling_request_input")).await;

            let responses_metadata = turn_context.turn_metadata_state.to_responses_metadata(
                sess.installation_id.clone(), window_id, CodexResponsesRequestKind::Turn,
            );
            // ⑤ 采样（含重试 + 流消费 + 工具执行）
            run_sampling_request(
                Arc::clone(&sess), Arc::clone(&step_context), Arc::clone(&turn_extension_data),
                Arc::clone(&turn_diff_tracker), &mut client_session, &responses_metadata,
                sampling_request_input, cancellation_token.child_token(),
            ).await
        }.await;
```
`core/src/session/turn.rs:226-297`

`can_drain_pending_input` 初值 = `input.is_empty()`（`:190`），注释解释了为什么：**turn 开头和 auto-compact 之后要先让模型跑一轮，不能立刻插话**。

### 4.2 采样结果处理 — 这就是"是否进下一轮"的判定

```rust
// codex-rs/core/src/session/turn.rs:298
        match sampling_request_result {
            Ok((sampling_request_output, sampling_request_input)) => {
                let SamplingRequestResult {
                    needs_follow_up: model_needs_follow_up,
                    last_agent_message: sampling_request_last_agent_message,
                } = sampling_request_output;
                can_drain_pending_input = true;
                let (has_pending_input, token_status, estimated_token_count) = async { ... }.await;
                let needs_follow_up = model_needs_follow_up || has_pending_input;   // ★ 核心判定
                let token_limit_reached = token_status.token_limit_reached;
                ...
                // as long as compaction works well in getting us way below the token limit,
                // we shouldn't worry about being in an infinite loop.
                if needs_follow_up
                    && (sess.take_new_context_window_request().await || token_limit_reached)
                {
                    if let Err(err) = run_auto_compact(
                        &sess, Arc::clone(&step_context), /*fallback_step_context*/ None,
                        &mut client_session,
                        InitialContextInjection::BeforeLastUserMessage(Arc::clone(&world_state)),
                        CompactionReason::ContextLimit, CompactionPhase::MidTurn,
                    ).await { ... }
                    can_drain_pending_input = !model_needs_follow_up;
                    continue;                                  // ← 压缩完重开一轮
                }

                if !needs_follow_up {
                    last_agent_message = sampling_request_last_agent_message;
                    let stop_outcome = run_turn_stop_hooks(&sess, &turn_context, stop_hook_active,
                                                           last_agent_message.clone()).await;
                    if stop_outcome.should_block {
                        if let Some(hook_prompt_message) =
                            build_hook_prompt_message(&stop_outcome.continuation_fragments)
                        {
                            sess.record_response_item_and_emit_turn_item(&turn_context, hook_prompt_message).await;
                            stop_hook_active = true;
                            continue;                          // ← Stop hook 强行续跑
                        } else { /* Warning: hook 想 block 但没给 prompt */ }
                    }
                    if stop_outcome.should_stop { break; }
                    if run_legacy_after_agent_hook(...).await { return Ok(None); }
                    break;                                     // ★ 唯一的正常出口
                }
                continue;
            }
```
`core/src/session/turn.rs:298-419`

**三条出循环的路径：**
1. `!needs_follow_up` 且 stop hook 不 block → `break`（`:416`），返回 `last_agent_message`。
2. 错误分支 → `break` 或 `return Err`（`:420-456`）。
3. hook block 输入 → `break`（`:237`）。

**错误处理三分支**（`:420-456`）：
```rust
// codex-rs/core/src/session/turn.rs:420
            Err(err @ CodexErr::TurnAborted) => { return Err(err); }     // 中断 → 上抛
            Err(codex_error @ CodexErr::InvalidImageRequest()) => {
                {
                    let mut state = sess.state.lock().await;
                    error_or_panic("Invalid image detected; sanitizing tool output to prevent poisoning");
                    if state.history.replace_last_turn_images("Invalid image") {
                        continue;                                        // 图片脏了 → 洗掉重试
                    }
                }
                ... break;
            }
            Err(e) => {
                info!("Turn error: {e:#}");
                ... 
                sess.send_event(&turn_context, event).await;
                // let the user continue the conversation
                break;                                                   // 其他错误 → 结束 turn，会话不死
            }
```

> 注意 `InvalidImageRequest` 那个分支有个防投毒设计：模型/工具塞了坏图片进 history，会把上一轮所有图片替换成 `"Invalid image"` 字符串再重试。

### 4.3 auto-compact 触发条件（阈值在哪）

`core/src/session/context_window.rs:24 context_window_token_status()`：
```rust
// codex-rs/core/src/session/context_window.rs:67
    let full_context_window_limit_reached =
        full_context_window_limit.is_some_and(|full_context_window_limit| {
            active_context_tokens >= full_context_window_limit
        });
    let token_limit_reached = auto_compact_scope_limit
        .is_some_and(|limit| auto_compact_scope_tokens >= limit)
        || full_context_window_limit_reached;
```
两个 scope（`AutoCompactTokenLimitScope`）：
- `Total`：整个 context 的 token 数 vs `model_info.auto_compact_token_limit()`
- `BodyAfterPrefix`：只算 prefill 之后新增的 token（`active - prefill_input_tokens`）vs 配置的 limit，同时还要看整个 window。

`models-manager/models.json` 里主流模型的 `context_window: 372000`、`auto_compact_token_limit: null`（即默认走 `full_context_window_limit`）。

---

## 5. 采样层：`run_sampling_request()` —— 重试循环

```rust
// codex-rs/core/src/session/turn.rs:1113
async fn run_sampling_request(
    sess: Arc<Session>,
    step_context: Arc<StepContext>,
    turn_store: Arc<codex_extension_api::ExtensionData>,
    turn_diff_tracker: SharedTurnDiffTracker,
    client_session: &mut ModelClientSession,
    responses_metadata: &CodexResponsesMetadata,
    input: Vec<ResponseItem>,
    cancellation_token: CancellationToken,
) -> CodexResult<(SamplingRequestResult, Vec<ResponseItem>)> {
    let turn_context = Arc::clone(&step_context.turn);
    let router = built_tools(sess.as_ref(), step_context.as_ref(), &cancellation_token).await?;  // ★ 每次采样重算工具集
    let base_instructions = sess.get_base_instructions().await;
    let tool_runtime = ToolCallRuntime::new(                          // ★ 并发闸门就在这里面
        Arc::clone(&router), Arc::clone(&sess),
        Arc::clone(&step_context), Arc::clone(&turn_diff_tracker),
    );
    let _code_mode_worker = sess.services.code_mode_service.start_turn_worker(...);
    let max_retries = turn_context.provider.info().stream_max_retries();
    let mut retries = 0;
    let mut initial_input = Some(input);
    let mut original_input = None;
    loop {
        let prompt_input = if let Some(input) = initial_input.take() { input }
                           else { sess.clone_history().await.for_prompt(&turn_context.model_info.input_modalities) };
        let prompt = build_prompt(prompt_input, router.as_ref(), turn_context.as_ref(), base_instructions.clone());
        let err = match try_run_sampling_request(...).await {
            Ok(output) => { return Ok((output, original_input.unwrap_or(prompt.input))); }
            Err(CodexErr::ContextWindowExceeded) => {
                sess.set_total_tokens_full(&turn_context).await;
                return Err(CodexErr::ContextWindowExceeded);           // 不重试
            }
            Err(CodexErr::UsageLimitReached(e)) => { ... return Err(...); }  // 不重试
            Err(err) => err,
        };
        if original_input.is_none() { original_input = Some(prompt.input); }
        if !err.is_retryable() { return Err(err); }
        handle_retryable_response_stream_error(
            &mut retries, max_retries, err, client_session, &sess, &turn_context,
            ResponsesStreamRequest::Sampling,
        ).await?;
        turn_context.turn_timing_state.record_sampling_retry();
    }
}
```
`core/src/session/turn.rs:1113-1208`

### 5.1 重试参数（具体数值）

| 常量 | 值 | 位置 |
|---|---|---|
| `DEFAULT_STREAM_MAX_RETRIES` | **5** | `model-provider-info/src/lib.rs:27` |
| `MAX_STREAM_MAX_RETRIES`（用户配置硬上限） | **100** | `model-provider-info/src/lib.rs:30` |
| `DEFAULT_STREAM_IDLE_TIMEOUT_MS` | **300_000**（5 分钟） | `model-provider-info/src/lib.rs:25` |
| `DEFAULT_REQUEST_MAX_RETRIES` | **4** | `model-provider-info/src/lib.rs:26` |
| `DEFAULT_WEBSOCKET_CONNECT_TIMEOUT_MS` | **15_000** | `model-provider-info/src/lib.rs:28` |
| `INITIAL_DELAY_MS` | **200** | `core/src/util.rs:8` |
| `BACKOFF_FACTOR` | **2.0** | `core/src/util.rs:9` |

指数退避 + ±10% 抖动：
```rust
// codex-rs/core/src/util.rs:85
pub fn backoff(attempt: u64) -> Duration {
    let exp = BACKOFF_FACTOR.powi(attempt.saturating_sub(1) as i32);
    let base = (INITIAL_DELAY_MS as f64 * exp) as u64;
    let jitter = rand::rng().random_range(0.9..1.1);
    Duration::from_millis((base as f64 * jitter) as u64)
}
```
所以退避序列约为 200ms → 400 → 800 → 1600 → 3200ms（各带 ±10%）。

### 5.2 重试耗尽 → WebSocket 降级 HTTP

```rust
// codex-rs/core/src/responses_retry.rs:31
    if *retries >= max_retries
        && client_session.try_switch_fallback_transport(
            &turn_context.session_telemetry, &turn_context.model_info,
        )
    {
        sess.send_event(turn_context, EventMsg::Warning(WarningEvent {
            message: format!("Falling back from WebSockets to HTTPS transport. {err:#}"),
        })).await;
        *retries = 0;                      // ★ 重试计数归零，用 HTTP 再来 5 次
        return Ok(());
    }
```
`core/src/responses_retry.rs:22-79`

第一次 WS 重试在 release build 里**静默**（不发事件给 UI）：
```rust
// codex-rs/core/src/responses_retry.rs:61
        let report_error = retry_count > 1
            || cfg!(debug_assertions)
            || !sess.services.model_client.responses_websocket_enabled();
```

`is_retryable()` 的白名单在 `protocol/src/error.rs:176`：只有 `Stream(..)` / `Timeout` 等是可重试的；`Sandbox`, `Fatal`, `ContextWindowExceeded`, `UsageLimitReached`, `TurnAborted`, `ServerOverloaded` 全部 **不可重试**。

### 5.3 每个 turn 重算工具集：`built_tools()`

```rust
// codex-rs/core/src/session/turn.rs:1218
pub(crate) async fn built_tools(
    sess: &Session, step_context: &StepContext, cancellation_token: &CancellationToken,
) -> CodexResult<Arc<ToolRouter>> { ... }
```
`:1226` 拉 MCP 工具列表 → `:1230` 加载 plugins → `:1245` 合并 connectors → `:1332` `build_mcp_tool_exposure()` 决定哪些 MCP 工具直接暴露、哪些走 deferred（tool_search 懒加载）→ `:1340` `ToolRouter::from_context(...)`。

最终 prompt：
```rust
// codex-rs/core/src/session/turn.rs:1085
pub(crate) fn build_prompt(
    input: Vec<ResponseItem>, router: &ToolRouter,
    turn_context: &TurnContext, base_instructions: BaseInstructions,
) -> Prompt {
    Prompt {
        input,
        tools: router.model_visible_specs(),
        parallel_tool_calls: turn_context.model_info.supports_parallel_tool_calls,   // ★ 由 models.json 决定
        base_instructions,
        output_schema: turn_context.final_output_json_schema.clone(),
        output_schema_strict: !crate::guardian::is_guardian_reviewer_source(&turn_context.session_source),
    }
}
```
`core/src/session/turn.rs:1085-1101`；`Prompt` 定义在 `core/src/client_common.rs:18`。
`models-manager/models.json` 里主流模型 `"supports_parallel_tool_calls": true`（第 19/132/243/350/... 行）。

---

## 6. ★ 流式消费：`try_run_sampling_request()`

### 6.1 流式还是阻塞？—— **全流式，且工具在流未结束时就开跑**

```rust
// codex-rs/core/src/session/turn.rs:1970
    let mut stream = client_session
        .stream(prompt, &turn_context.model_info, &turn_context.session_telemetry,
                turn_context.reasoning_effort.clone(), turn_context.reasoning_summary,
                turn_context.config.service_tier.clone(), responses_metadata, &inference_trace)
        .instrument(trace_span!("stream_request"))
        .or_cancel(&cancellation_token)
        .await??;
    let mut in_flight: FuturesOrdered<BoxFuture<'static, CodexResult<ResponseInputItem>>> =
        FuturesOrdered::new();
    let mut needs_follow_up = false;
    let mut last_agent_message: Option<String> = None;
    let mut active_item: Option<TurnItem> = None;
    ...
    let outcome: CodexResult<SamplingRequestResult> = loop {
        ...
        let event = match stream.next()
            .instrument(trace_span!(parent: &handle_responses, "receiving"))
            .or_cancel(&cancellation_token).await
        {
            Ok(event) => event,
            Err(codex_async_utils::CancelErr::Cancelled) => break Err(CodexErr::TurnAborted),
        };
        let event = match event {
            Some(Ok(event)) => event,
            Some(Err(err)) => break Err(err),
            None => break Err(CodexErr::Stream("stream closed before response.completed".into(), None)),
        };
        match event {
            ResponseEvent::Created => {}
            ResponseEvent::OutputItemDone(mut item) => { ... }
            ResponseEvent::OutputItemAdded(mut item) => { ... }
            ResponseEvent::OutputTextDelta(delta) => { ... }
            ResponseEvent::ToolCallInputDelta { .. } => { ... }
            ResponseEvent::ReasoningSummaryDelta { .. } => { ... }
            ResponseEvent::Completed { token_usage, end_turn, .. } => { ... break Ok(...); }
            ...
        }
    };
```
`core/src/session/turn.rs:1940-2454`

**`ResponseEvent` 全集**（`codex-api/src/common.rs:74-121`，共 16 个变体）：
`Created` / `SafetyBuffering` / `OutputItemDone` / `OutputItemAdded` / `ServerModel` / `ModelVerifications` / `TurnModerationMetadata` / `ServerReasoningIncluded` / `Completed{response_id, token_usage, end_turn}` / `OutputTextDelta` / `ToolCallInputDelta` / `ReasoningSummaryDelta` / `ReasoningSummaryDone` / `ReasoningContentDelta` / `ReasoningSummaryPartAdded` / `RateLimits` / `ModelsEtag`。

### 6.2 `OutputItemDone` —— 工具调用被**立即 spawn**

```rust
// codex-rs/core/src/session/turn.rs:2120
                let output_result =
                    match handle_output_item_done(&mut ctx, item, previously_streamed_item)
                        .instrument(handle_responses).await
                    {
                        Ok(output_result) => output_result,
                        Err(err) => break Err(err),
                    };
                if let Some(tool_future) = output_result.tool_future {
                    in_flight.push_back(tool_future);        // ★ 收集，但 spawn 早就发生了
                }
                if let Some(agent_message) = output_result.last_agent_message {
                    last_agent_message = Some(agent_message);
                }
                needs_follow_up |= output_result.needs_follow_up;
```
`core/src/session/turn.rs:2120-2134`

### 6.3 `Completed` —— 是否需要下一轮的信号源

```rust
// codex-rs/core/src/session/turn.rs:2278
            ResponseEvent::Completed { token_usage, end_turn, .. } => {
                flush_assistant_text_segments_all(...).await;
                let budget_result = sess.record_token_usage_info(&turn_context, token_usage.as_ref()).await;
                should_emit_token_count = true;
                should_emit_turn_diff = true;
                if let Err(err) = budget_result { break Err(err); }
                if let Some(false) = end_turn {
                    needs_follow_up = true;                  // ★ 服务端明说"没结束"
                }
                break Ok(SamplingRequestResult { needs_follow_up, last_agent_message });
            }
```
`core/src/session/turn.rs:2278-2305`

所以 `needs_follow_up` 有 **三个来源**：
1. `handle_output_item_done` 里模型发了 tool call → `output.needs_follow_up = true`（`core/src/stream_events_utils.rs:356`）
2. 服务端 `end_turn == Some(false)`（`turn.rs:2298`）
3. run_turn 层：`has_pending_input`（用户插话，`turn.rs:319`）

### 6.4 流结束后的收尾（turn.rs:2455-2496）

```rust
// codex-rs/core/src/session/turn.rs:2455
    drop(sampling_timing_guard);
    flush_assistant_text_segments_all(&sess, &turn_context, plan_mode_state.as_mut(),
                                      &mut assistant_message_stream_parsers).await;
    let tool_blocking_timing_guard = if in_flight.is_empty() { None }
                                     else { Some(turn_context.turn_timing_state.begin_tool_blocking()) };
    drain_in_flight(&mut in_flight, sess.clone(), turn_context.clone()).await?;   // ★ 等所有工具跑完
    drop(tool_blocking_timing_guard);

    if should_emit_token_count {
        // A tool call such as request_user_input can intentionally pause the turn. Emit token
        // counts only after pending tools resolve so clients do not see progress events while the
        // turn is waiting on the user. ...
        sess.send_token_count_event(&turn_context).await;
    }
    if cancellation_token.is_cancelled() { return Err(CodexErr::TurnAborted); }
    if should_emit_turn_diff {
        let unified_diff = { let tracker = turn_diff_tracker.lock().await; tracker.get_unified_diff() };
        if let Some(unified_diff) = unified_diff {
            sess.clone().send_event(&turn_context, EventMsg::TurnDiff(TurnDiffEvent { unified_diff })).await;
        }
    }
    outcome
```

`drain_in_flight()`（`core/src/session/turn.rs:1893`）把每个工具结果写回 history：
```rust
// codex-rs/core/src/session/turn.rs:1893
async fn drain_in_flight(
    in_flight: &mut FuturesOrdered<BoxFuture<'static, CodexResult<ResponseInputItem>>>,
    sess: Arc<Session>, turn_context: Arc<TurnContext>,
) -> CodexResult<()> {
    while let Some(res) = in_flight.next().await {
        match res {
            Ok(response_input) => {
                let response_item = response_input.into();
                sess.record_conversation_items(&turn_context, std::slice::from_ref(&response_item)).await;
                mark_thread_memory_mode_polluted_if_external_context(...).await;
            }
            Err(err) => { error_or_panic(format!("in-flight tool future failed during drain: {err}")); }
        }
    }
    Ok(())
}
```
**用 `FuturesOrdered` 而非 `FuturesUnordered`**：结果**按模型发出的顺序**写进 history，与完成顺序无关 → 保证 history 可复现。

---

## 7. 一轮迭代的完整数据流（模型输出 → 校验 → 鉴权 → 路由 → 执行 → observation）

```
 ┌─ ResponseEvent::OutputItemDone(ResponseItem)                    turn.rs:2046
 │
 ├─► handle_output_item_done()                          stream_events_utils.rs:319
 │     │
 │     ├─ [校验/解析] ToolRouter::build_tool_call(item)          router.rs:113
 │     │     FunctionCall        → ToolPayload::Function{arguments}
 │     │     CustomToolCall      → ToolPayload::Custom{input}
 │     │     ToolSearchCall(client) → serde_json 解析 SearchToolCallParams
 │     │                             失败 → Err(RespondToModel)   router.rs:135-140
 │     │     其他               → Ok(None)（不是工具调用）
 │     │
 │     ├─ Ok(Some(call)):                            stream_events_utils.rs:329
 │     │    • accept_mailbox_delivery_for_current_turn()          :330
 │     │    • tracing::info!("ToolCall: {} {}")                   :339
 │     │    • record_completed_response_item()  ← 先落 history/rollout，
 │     │      即使后面 turn 被 cancel，history 也不丢             :346
 │     │    • tool_future = Box::pin(tool_runtime.handle_tool_call(call, child_token))  :350
 │     │    • output.needs_follow_up = true                       :356
 │     │
 │     ├─ Ok(None):   非工具项（message / reasoning / web_search）
 │     │    finalize_non_tool_response_item() → emit ItemStarted/ItemCompleted
 │     │    → record_completed_response_item_with_finalized_facts()  :382
 │     │    → output.last_agent_message                            :390
 │     │
 │     ├─ Err(RespondToModel(msg)):  解析失败/被拒
 │     │    直接合成一条 FunctionCallOutput 塞回 history，needs_follow_up=true  :393-413
 │     │
 │     └─ Err(Fatal(msg)) → CodexErr::Fatal，整个 turn 挂        :415-417
 │
 ▼
 ToolCallRuntime::handle_tool_call()                          parallel.rs:75
   └─► handle_tool_call_with_source(call, ToolCallSource::Direct, token)   parallel.rs:94
         │  【这是同步 fn，函数体在被调用的瞬间就执行 → tokio::spawn 立刻发生】
         │
         ├─ supports_parallel = router.tool_supports_parallel(&call)   parallel.rs:100
         ├─ tokio::spawn(async move {                                  parallel.rs:131
         │      let _guard = if supports_parallel {
         │          Either::Left(lock.read().await)      // ★ 并发闸门：读锁
         │      } else {
         │          Either::Right(lock.write().await)    // ★ 独占闸门：写锁
         │      };
         │      router.dispatch_tool_call_with_terminal_outcome(...)   parallel.rs:144
         │  })
         │
         └─ tokio::select! { dispatch_handle | cancellation_token.cancelled() }  parallel.rs:160
                取消时 → aborted_response()，文本 "aborted by user after {secs:.1}s"  parallel.rs:248
 ▼
 ToolRouter::dispatch_tool_call_with_terminal_outcome()          router.rs:188
   └─► 组装 ToolInvocation { session, turn, step_context, cancellation_token,
                             tracker, call_id, tool_name, source, payload }   router.rs:229
   └─► ToolRegistry::dispatch_any_with_terminal_outcome()      registry.rs:405
         │
         ├─ [计数] turn_state.tool_calls += 1                   registry.rs:433-439
         ├─ [路由] self.tool(&tool_name)  → HashMap<ToolName, Arc<dyn CoreToolRuntime>>
         │      找不到 → RespondToModel("unsupported call: {name}")   registry.rs:442-461
         ├─ [类型校验] tool.matches_kind(&payload)
         │      不匹配 → Fatal("tool {name} invoked with incompatible payload")  registry.rs:475-491
         ├─ notify_tool_start()                                  registry.rs:493
         ├─ [Hook] run_pre_tool_use_hooks()                      registry.rs:495-539
         │      Blocked(msg)  → RespondToModel(msg)，outcome=Blocked
         │      Continue{updated_input} → 用 hook 改写后的参数重建 invocation
         ├─ [执行] handle_any_tool(tool, invocation)             registry.rs:556 / :686
         │      └─► tool.handle(invocation)  ← 具体 handler
         │              shell / apply_patch / unified_exec 内部再走
         │              ToolOrchestrator::run()  （见 §8：鉴权 + 沙箱）
         ├─ [Hook] run_post_tool_use_hooks()                     registry.rs:583-598
         │      should_block → RespondToModel(feedback)          registry.rs:638-646
         │      feedback_message → 包一层 PostToolUseFeedbackOutput 替换模型可见输出  :647-655
         └─ notify_tool_finish_if_unclaimed(outcome)             registry.rs:625
                outcome ∈ { Completed{success}, Failed{handler_executed}, Blocked, Aborted }
 ▼
 AnyToolResult → ResponseInputItem  （parallel.rs:87 into_response()）
 ▼
 in_flight.push_back(future)  →  drain_in_flight()               turn.rs:1893
 ▼
 sess.record_conversation_items()   ← observation 进 history      turn.rs:1902
 ▼
 下一轮 loop：sess.clone_history().for_prompt(...)                turn.rs:272-278
```

失败时的兜底 observation（`parallel.rs:210 failure_response()`）——按 payload 类型合成不同的 output item，`success: Some(false)`：
```rust
// codex-rs/core/src/tools/parallel.rs:210
    fn failure_response(call: ToolCall, err: FunctionCallError) -> ResponseInputItem {
        let message = err.to_string();
        match call.payload {
            ToolPayload::ToolSearch { .. } => ResponseInputItem::ToolSearchOutput { ... },
            ToolPayload::Custom { .. }     => ResponseInputItem::CustomToolCallOutput { ... success: Some(false) },
            _                              => ResponseInputItem::FunctionCallOutput { ... success: Some(false) },
        }
    }
```

---

## 8. 鉴权 / 沙箱：`ToolOrchestrator::run()`

文件头注释就是一句总纲（`core/src/tools/orchestrator.rs:1-8`）：
> Central place for approvals + sandbox selection + retry semantics. Drives a simple sequence for any ToolRuntime: **approval → select sandbox → attempt → retry with an escalated sandbox strategy on denial** (no re-approval thanks to caching).

```rust
// codex-rs/core/src/tools/orchestrator.rs:137
    pub async fn run<Rq, Out, T>(
        &mut self, tool: &mut T, req: &Rq, tool_ctx: &ToolCtx,
        turn_ctx: &crate::session::turn_context::TurnContext,
        approval_policy: AskForApproval,
    ) -> Result<OrchestratorRunResult<Out>, ToolError>
```

**Step 1 — 鉴权**（`:155-217`）
```rust
    let requirement = tool.exec_approval_requirement(req).unwrap_or_else(|| {
        default_exec_approval_requirement(approval_policy, &file_system_sandbox_policy)
    });
    match &requirement {
        ExecApprovalRequirement::Skip { .. }   => { /* strict_auto_review 时仍走 Guardian 审 */ }
        ExecApprovalRequirement::Forbidden { reason } => return Err(ToolError::Rejected(reason.clone())),
        ExecApprovalRequirement::NeedsApproval { reason, .. } => {
            resolve_tool_apporval(tool, req, tool_ctx.call_id.as_str(), approval_ctx, tool_ctx,
                if strict_auto_review { ApprovalReviewer::Guardian }
                else { ApprovalReviewer::for_turn(turn_ctx) }, &otel).await?;
            already_approved = true;
        }
    }
```
（`resolve_tool_apporval` 拼写错误是原文，见 `core/src/tools/approvals.rs:180`。）

默认策略表（`core/src/tools/sandboxing.rs:199 default_exec_approval_requirement`，doc 注释 `:193-198`）：
```
/// - Never: do not ask
/// - OnRequest: ask unless filesystem access is unrestricted
/// - Granular: ask unless filesystem access is unrestricted, but auto-reject
///   when granular sandbox approval is disabled.
/// - UnlessTrusted: always ask
```

**Step 2 — 选沙箱 + 第一次尝试**（`:219-284`）
`sandbox_override_for_first_attempt()` → `SandboxManager::should_sandbox()` → `select_initial()` → `SandboxAttempt{...}` → `run_attempt()`。

**Step 3 — 沙箱拒绝 → 升级重试**（`:294-491`）
只有拿到 `CodexErr::Sandbox(SandboxErr::Denied{..})` 才会走这条路，且要同时满足：
- `tool.escalate_on_failure()`（`:318`）
- `tool.wants_no_sandbox_approval(approval_policy)`（`:336`；`Never`/`OnRequest` 下不重试，除非是网络审批场景 `:337-346`）
- `unsandboxed_execution_allowed(&file_system_sandbox_policy)` 或有网络审批上下文（`:361`）

然后二次审批（call_id 变成 `"{call_id}:retry"`，`:398`），再 `run_attempt()`（`:459-462`）。
retry reason 文案是硬编码的：
```rust
// codex-rs/core/src/tools/orchestrator.rs:517
fn build_denial_reason_from_output(_output: &ExecToolCallOutput) -> String {
    // Keep approval reason terse and stable for UX/tests, ...
    "command failed; retry without sandbox?".to_string()
}
```
遥测标签：`"denied"` / `"escalated"` / `"timed_out"` / `"signal"`（`:508-515`）。

---

## 9. ★ 并发工具调用怎么处理（重点）

### 9.1 两级并发

**第一级：告诉模型可以并发** —— `Prompt.parallel_tool_calls = model_info.supports_parallel_tool_calls`（`turn.rs:1094`，`client_common.rs:27`）。models.json 里主流模型均为 `true`。

**第二级：本地执行的闸门** —— `ToolCallRuntime.parallel_execution: Arc<RwLock<()>>`：

```rust
// codex-rs/core/src/tools/parallel.rs:41
#[derive(Clone)]
pub(crate) struct ToolCallRuntime {
    router: Arc<ToolRouter>,
    session: Arc<Session>,
    // Tool calls may run later, so retain the step whose tool list advertised them.
    step_context: Arc<StepContext>,
    tracker: SharedTurnDiffTracker,
    parallel_execution: Arc<RwLock<()>>,     // ★
}
```

```rust
// codex-rs/core/src/tools/parallel.rs:131
        let mut dispatch_handle: AbortOnDropHandle<Result<AnyToolResult, FunctionCallError>> =
            AbortOnDropHandle::new(tokio::spawn(async move {
                let _guard = if supports_parallel {
                    Either::Left(lock.read().await)      // 读锁：多个并发工具共存
                } else {
                    Either::Right(lock.write().await)    // 写锁：独占，把所有人挡住
                };
                // Admission through the parallel-execution gate marks the end
                // of dispatch waiting and the start of handler execution.
                if let Some(execution_started_at) = execution_started_at {
                    let _ = execution_started_at.set(Instant::now());
                }
                router.dispatch_tool_call_with_terminal_outcome(
                    session, step_context, invocation_cancellation_token, tracker,
                    dispatch_call, source, dispatch_terminal_outcome_reached,
                ).instrument(dispatch_span.clone()).await
            }));
```
`core/src/tools/parallel.rs:131-156`

**语义**：tokio 的 `RwLock` 是**写优先/FIFO 公平**的，所以一个写锁工具会：
- 等前面所有读锁工具跑完，
- 且挡住它后面的所有工具。
效果就是：**"一批并行安全的工具可以并跑；遇到一个不安全的，它前后都被串行化"**。这个 gate 的作用域是**一次 sampling request**（`ToolCallRuntime` 在 `run_sampling_request` @ `turn.rs:1128` 建一次，跨重试复用）。

### 9.2 谁能并行？

`ToolExecutor::supports_parallel_tool_calls()` **默认 false**：
```rust
// codex-rs/tools/src/tool_executor.rs:64
    fn supports_parallel_tool_calls(&self) -> bool {
        false
    }
```

显式 override 为 `true` 的（grep 结果）：
| 工具 | 位置 |
|---|---|
| `shell_command` | `core/src/tools/handlers/shell/shell_command.rs:152` |
| `unified_exec` / `exec_command` | `core/src/tools/handlers/unified_exec/exec_command.rs:96` |
| `view_image` | `core/src/tools/handlers/view_image.rs:75` |
| `tool_search` | `core/src/tools/handlers/tool_search.rs:106` |
| MCP 工具（**条件性**） | `core/src/tools/handlers/mcp.rs:76` |
| `read_mcp_resource` / `list_mcp_resources` / `list_mcp_resource_templates` | `core/src/tools/handlers/mcp_resource/*.rs` |
| `list_available_plugins_to_install` / `request_plugin_install` | `.../list_available_plugins_to_install.rs:66`, `request_plugin_install.rs:81` |
| extension tools | `core/src/tools/handlers/extension_tools.rs:47` |

MCP 的条件很有意思——**只信任 `readOnlyHint` 注解**：
```rust
// codex-rs/core/src/tools/handlers/mcp.rs:76
    fn supports_parallel_tool_calls(&self) -> bool {
        // Correctly implemented MCP servers should tolerate parallel calls to
        // tools that advertise themselves as read-only.
        self.tool_info.supports_parallel_tool_calls
            || self.tool_info.tool.annotations.as_ref()
                   .and_then(|annotations| annotations.read_only_hint)
        ...
```

**`apply_patch` 不在列表里 → 默认 false → 写锁独占**。这是正确的：并发打 patch 会打架。

Hidden 的工具永远不并行：
```rust
// codex-rs/core/src/tools/registry.rs:267
    fn supports_parallel_tool_calls(&self) -> bool {
        self.exposure != ToolExposure::Hidden && self.handler.supports_parallel_tool_calls()
    }
```

### 9.3 取消 / abort 的三种路径

```rust
// codex-rs/core/src/tools/parallel.rs:158
        async move {
            let _tool_call_timing_guard = tool_call_timing_guard;
            tokio::select! {
                res = &mut dispatch_handle => res.map_err(Self::tool_task_join_error)?,
                _ = cancellation_token.cancelled() => {
                    if terminal_outcome_reached.load(Ordering::Acquire) || dispatch_handle.is_finished() {
                        dispatch_handle.await.map_err(Self::tool_task_join_error)?   // 已经跑完了，用真结果
                    } else {
                        let secs = started.elapsed().as_secs_f32().max(0.1);
                        abort_dispatch_span.record("aborted", true);
                        if wait_for_runtime_cancellation {
                            // The abort owns the terminal outcome; await only so
                            // the runtime can finish process teardown.
                            ... dispatch_handle.await ...     // 等 handler 自己收尾（杀子进程）
                        } else {
                            dispatch_handle.abort();          // 直接砍
                            ...
                        }
                        let response = Self::aborted_response(&call, secs);
                        notify_tool_aborted(...).await;
                        Ok(response)
                    }
                },
            }
        }
```
`core/src/tools/parallel.rs:158-200`

`waits_for_runtime_cancellation()` 默认 `false`（`registry.rs:58`），**只有 `shell_command` 返回 true**（`core/src/tools/handlers/shell/shell_command.rs:245`）——因为它得先把子进程杀干净。

`terminal_outcome_reached: Arc<AtomicBool>` 是一把「谁先到终点谁负责发 lifecycle 事件」的旗子（`registry.rs:673 notify_tool_finish_if_unclaimed()` 里 `swap(true, AcqRel)`），保证 abort 和正常完成**不会重复上报**。

abort 的模型可见文本也是硬编码的：
```rust
// codex-rs/core/src/tools/parallel.rs:248
    fn abort_message(call: &ToolCall, secs: f32) -> String {
        if call.tool_name.namespace.is_none()
            && matches!(call.tool_name.name.as_str(), "shell_command" | "unified_exec")
        {
            format!("Wall time: {secs:.1} seconds\naborted by user")
        } else {
            format!("aborted by user after {secs:.1}s")
        }
    }
```

---

## 10. 传输层：SSE vs WebSocket

```rust
// codex-rs/core/src/client.rs:1774
    pub async fn stream(&mut self, prompt: &Prompt, model_info: &ModelInfo, ...) -> Result<ResponseStream> {
        let wire_api = self.client.state.provider.info().wire_api;
        match wire_api {
            WireApi::Responses => {
                if self.client.responses_websocket_enabled() {
                    match self.stream_responses_websocket(..., /*warmup*/ false, ...).await? {
                        WebsocketStreamOutcome::Stream(stream) => return Ok(stream),
                        WebsocketStreamOutcome::FallbackToHttp => {
                            self.try_switch_fallback_transport(session_telemetry, model_info);
                        }
                    }
                }
                self.stream_responses_api(prompt, model_info, ...).await   // HTTP SSE
            }
            ...
        }
    }
```
`core/src/client.rs:1774-1825`；`stream_responses_api` @ `:1395`，`stream_responses_websocket` @ `:1523`。

```rust
// codex-rs/core/src/client.rs:928
    pub fn responses_websocket_enabled(&self) -> bool {
        if !self.state.provider.info().supports_websockets
            || self.state.disable_websockets.load(Ordering::Relaxed)
        { return false; }
        true
    }
```

WS 降级是**会话级永久性**的（`try_switch_fallback_transport` @ `:1833` 调 `force_http_fallback`，并重置 `websocket_session`）。

`ResponseStream` 本身是个 `mpsc::Receiver<Result<ResponseEvent>>` 的包装（`core/src/client_common.rs:104-123`），带一个 `consumer_dropped: CancellationToken` —— **消费者一 drop，映射任务就被通知取消**，避免后台继续解析已经没人要的流。

---

## 11. 状态机总结

Codex **没有**一个显式的 `enum AgentLoopState`。状态分散在三个层面：

### (a) Task 层（显式，唯一真正的状态机）
`ActiveTurn: Option<...>` × `RunningTask` 存在与否：
- **Idle**：`session.active_turn == None`
- **Running**：`active_turn.task == Some(RunningTask)`
- **Aborting**：`cancellation_token.cancel()` 已发，等 `done.notified()` 或 100ms 超时
- 终态事件：`TurnComplete` / `TurnAborted`（`core/src/tasks/mod.rs:754-781`）
- `TurnAbortReason`：`Interrupted`（用户 Ctrl-C）/ `Replaced`（新任务顶掉旧的）

### (b) Turn 循环层（隐式，靠布尔量）
| 变量 | 位置 | 含义 |
|---|---|---|
| `needs_follow_up` | `turn.rs:319` | 是否再转一圈（有 tool call / `end_turn=false` / 有 pending input） |
| `can_drain_pending_input` | `turn.rs:190, 304, 369` | 这一圈能不能排空用户插话 |
| `token_limit_reached` | `turn.rs:320` | 触发 mid-turn auto-compact |
| `stop_hook_active` | `turn.rs:211, 391` | Stop hook 已经强行续过一次（防死循环） |
| `last_agent_message` | `turn.rs:210` | 最终返回值 |

### (c) 流消费层（隐式，靠可选项）
| 变量 | 位置 | 含义 |
|---|---|---|
| `active_item: Option<TurnItem>` | `turn.rs:1988` | 当前正在流式接收的 item（delta 归属它） |
| `active_item_is_streaming_to_client` | `turn.rs:2001` | 有 turn-item contributor 时要延迟推送 |
| `active_tool_argument_diff_consumer` | `turn.rs:1989` | 工具参数的流式 diff（apply_patch 边流边显示） |
| `in_flight: FuturesOrdered<...>` | `turn.rs:1984` | 已 spawn 的工具 future（顺序收集） |
| `PlanModeStreamState` | `turn.rs:1372` | plan 模式的 `<proposed_plan>` 解析状态 |

### (d) 另一个小状态机：`MailboxDeliveryPhase`
`core/src/state/turn.rs:37-53` 有明确的 doc 注释：
```
/// State machine:
/// - A turn starts in `CurrentTurn`, so queued child mail can join the next model request for that turn.
/// - After user-visible terminal output is recorded, we switch to `NextTurn` to leave late child mail
///   queued instead of extending an already shown answer.
/// - If the same task later gets explicit same-turn work again (a steered user prompt or a tool call
///   after an untagged preamble), we reopen `CurrentTurn` so that pending child mail is drained into
///   that follow-up request.
pub(crate) enum MailboxDeliveryPhase { CurrentTurn, NextTurn }
```
用于多 agent 场景：子 agent 发来的信件该并入当前 turn 还是等下一轮。

---

## 12. 值得学习 / 出乎意料的设计

1. **工具先落盘再执行**：`record_completed_response_item()` 在 spawn 工具之前调用（`stream_events_utils.rs:346`），注释写得很清楚——「This records items immediately so history and rollout stay in sync even if the turn is later cancelled」（`stream_events_utils.rs:220-222`）。也就是说被 Ctrl-C 时，history 里已有 tool call，只是没有 output；下次 resume 时不会出现"孤儿"。

2. **`FuturesOrdered` 而不是 `FuturesUnordered`**：工具结果按模型发出顺序写 history（`turn.rs:1984`, `:1898`）。加上 `RwLock` 闸门，得到"执行可以乱序并发、记录必须有序"的组合。

3. **`RwLock<()>` 当并发闸门**是很巧的：不需要 semaphore + 计数，读锁天然表达"我可以和别的读者共存"，写锁天然表达"我要独占"。而且 tokio RwLock 的公平性直接给了 barrier 语义。

4. **step_context 冻结**（`core/src/session/step_context.rs:13`）：注释 "The fixed MCP tool list used for this exact sampling request"。工具列表、MCP manager、环境快照在一次采样请求内是**不可变的**，工具执行时用的是**当初广告给模型的那份**（`parallel.rs:45` 注释："Tool calls may run later, so retain the step whose tool list advertised them"）。这避免了「模型看到工具 A，执行时 A 已经没了」的竞态。

5. **`preempt_for_mailbox_mail`**（`turn.rs:2098-2141`）：如果模型正在输出 reasoning 或 commentary（不是最终答案），而此时子 agent 的信件到了，**直接打断当前流**，`break Ok(needs_follow_up: true)` 去开新一轮把信件塞进去。注释还标了 `// todo: remove before stabilizing multi-agent v2`。

6. **无限循环的防护是靠压缩**而不是硬上限。`turn.rs:346` 的注释：
   > `// as long as compaction works well in getting us way below the token limit, we shouldn't worry about being in an infinite loop.`
   
   **没有 max_iterations / max_turns 常量**。

7. **图片投毒防护**（`turn.rs:423-445`）：`InvalidImageRequest` 时把上一轮 history 里的图片全替换成 `"Invalid image"` 再重试，注释：`"Invalid image detected; sanitizing tool output to prevent poisoning"`。

8. **Guardian**：`strict_auto_review` 打开时，连 `ExecApprovalRequirement::Skip` 的工具也要过一遍 LLM 审批（`orchestrator.rs:161-180`），而且沙箱升级重试要**重新审**（`orchestrator.rs:384-388` 注释："Strict auto-review approval covers the sandboxed attempt only; retrying without the sandbox requires a fresh guardian review"）。

9. **`error_or_panic()`**（`core/src/util.rs:92`）：debug build panic，release build 只 log。用在"这不该发生"的地方，比如 `OutputTextDelta without active item`（`turn.rs:2335`）。

---

## 13. 这个项目在 Agent Loop 上「没做」的事

1. **没有 max iterations / max turns 上限**。全靠 auto-compact 把 token 压下去来避免无限循环。grep 不到任何 `MAX_ITERATIONS` / `max_steps` 之类的常量。唯一的"防死循环"是 `stop_hook_active`（`turn.rs:211`）——Stop hook 只能强行续跑一次。

2. **没有显式的 `enum LoopState` 状态机**。turn 循环的状态完全由局部布尔变量表达，没有集中的状态转移表。唯一显式 doc 的状态机是 `MailboxDeliveryPhase`（`core/src/state/turn.rs:37`）。

3. **工具输出没有在 loop 层做 token 预算裁剪**。截断发生在更下层的 `context_manager/history.rs:463 truncate_function_output_payload()`，主循环对此无感知。

4. **没有 speculative / prefetch 下一轮**。除了 session 启动时的 `prewarmed_client_session`（`tasks/regular.rs:59`），turn 之间没有推测执行。

5. **没有工具调用的重试**（模型层面）。工具失败就是失败，作为 observation 回给模型让它自己决定。只有**沙箱拒绝**才会有一次升级重试（`orchestrator.rs:459`），而且那是"换更宽的权限再跑一次"，不是"同样的调用再来一次"。

6. **一个 Session 同时只能跑一个 Task**。`spawn_task` 上来就 `abort_all_tasks(Replaced)`（`tasks/mod.rs:320`）。真正的并行 agent 走的是子 agent 路线（`core/src/agent/` + `tools/handlers/multi_agents*`），是另一套 Session。

7. **没有 loop 层的 observation 摘要/压缩**。工具结果原样进 history，压缩是整体 compaction 的事。

---

## 14. 关键文件速查

| 文件 | 行 | 内容 |
|---|---|---|
| `core/src/session/turn.rs` | 143 | `run_turn()` — 主循环入口 |
| `core/src/session/turn.rs` | **226** | **★ agent 主循环 `loop {}`** |
| `core/src/session/turn.rs` | 319 | `needs_follow_up = model_needs_follow_up \|\| has_pending_input` |
| `core/src/session/turn.rs` | 347-371 | mid-turn auto-compact |
| `core/src/session/turn.rs` | 416 | 唯一的正常 `break` |
| `core/src/session/turn.rs` | 1085 | `build_prompt()` |
| `core/src/session/turn.rs` | 1113 | `run_sampling_request()` — 重试循环 |
| `core/src/session/turn.rs` | 1218 | `built_tools()` — 每轮重算工具集 |
| `core/src/session/turn.rs` | 1893 | `drain_in_flight()` |
| `core/src/session/turn.rs` | 1940 | `try_run_sampling_request()` — 流消费 |
| `core/src/session/turn.rs` | 2003 | 流事件 `loop {}` |
| `core/src/session/turn.rs` | 2278 | `ResponseEvent::Completed` → `end_turn` |
| `core/src/stream_events_utils.rs` | 319 | `handle_output_item_done()` — 模型输出分流 |
| `core/src/tools/router.rs` | 113 | `build_tool_call()` — 解析/校验 |
| `core/src/tools/router.rs` | 188 | `dispatch_tool_call_with_terminal_outcome()` |
| `core/src/tools/parallel.rs` | 42-49 | `ToolCallRuntime` + `parallel_execution: RwLock<()>` |
| `core/src/tools/parallel.rs` | 131-156 | **★ 并发闸门 read/write lock + tokio::spawn** |
| `core/src/tools/parallel.rs` | 158-200 | 取消/abort 的 `select!` |
| `core/src/tools/registry.rs` | 405 | `dispatch_any_with_terminal_outcome()` — 路由+hooks+执行 |
| `core/src/tools/orchestrator.rs` | 137 | `ToolOrchestrator::run()` — 鉴权+沙箱+升级重试 |
| `core/src/tools/sandboxing.rs` | 157/199 | `ExecApprovalRequirement` / `default_exec_approval_requirement()` |
| `core/src/tasks/mod.rs` | 214 | `trait SessionTask` |
| `core/src/tasks/mod.rs` | 314/325 | `spawn_task()` / `start_task()` |
| `core/src/tasks/mod.rs` | 563/834 | `on_task_finished()` / `handle_task_abort()` |
| `core/src/tasks/regular.rs` | 73 | Task 循环 |
| `core/src/session/handlers.rs` | 714 | `submission_loop()` — Op 事件泵 |
| `core/src/session/handlers.rs` | 231 | steer vs. new-turn 分叉 |
| `core/src/state/turn.rs` | 30/66/72/87 | `ActiveTurn` / `TaskKind` / `RunningTask` / `TurnState` |
| `core/src/client.rs` | 1774 | `ModelClientSession::stream()` — WS/SSE 选路 |
| `core/src/responses_retry.rs` | 22 | 重试 + WS→HTTP 降级 |
| `core/src/util.rs` | 8-9, 85 | `INITIAL_DELAY_MS=200`, `BACKOFF_FACTOR=2.0`, `backoff()` |
| `model-provider-info/src/lib.rs` | 25-31 | 所有超时/重试默认值 |
| `codex-api/src/common.rs` | 74 | `enum ResponseEvent` |
| `core/src/client_common.rs` | 18 | `struct Prompt` |
| `core/src/session/context_window.rs` | 24 | `context_window_token_status()` — compact 阈值 |
| `core/src/session/step_context.rs` | 13 | `StepContext` — 一次采样请求的冻结视图 |
| `tools/src/tool_executor.rs` | 64 | `supports_parallel_tool_calls()` 默认 `false` |
