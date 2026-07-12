# Q5 — Agent Loop 如何判断结束？（ClaudeCode vs Codex 双项目深挖）

> 问题：主循环退出的确切条件是什么？靠 `stop_reason == "end_turn"`？靠模型没有发起 tool_use？靠某个显式完成信号？有没有最大轮数上限？预算耗尽怎么退出？用户中断怎么退出？
>
> **一句话结论**：两个项目**都不看 `stop_reason == "end_turn"`**。它们的循环控制变量都叫 `needsFollowUp` / `needs_follow_up`，判据是**「模型这一轮有没有发起 tool_use / function call」**——有就再转一圈，没有就准备退出。差别在于：ClaudeCode 在循环内枚举了 11 种 Terminal 退出原因、并叠了 `maxTurns` / USD 预算 / 结构化输出重试三道客户端硬闸；Codex **完全没有轮数上限**，靠压缩兜底，且额外尊重服务端下发的 `end_turn: false` 作为「继续」覆盖信号，中断走的是硬 abort（返回 `Err(TurnAborted)`）。

---

## 一、ClaudeCode（JS/TS）

### 1.1 主循环骨架

主循环在 `src/query.ts` 的 `queryLoop()`（`@241`），核心是一个 `while (true)`（`@307`）。对外导出的 `query()`（`@219`）只是包一层，`queryLoop` 用 `yield*` 委托，并返回一个 `Terminal` 值：

```ts
// src/query.ts:219
export async function* query(params: QueryParams): AsyncGenerator<..., Terminal> {
  const consumedCommandUuids: string[] = []
  const terminal = yield* queryLoop(params, consumedCommandUuids)   // ← 拿到退出原因
  for (const uuid of consumedCommandUuids) notifyCommandLifecycle(uuid, 'completed')
  return terminal
}
```

跨迭代的可变状态是 `State`（`@204`），每轮循环顶部解构，`continue` 时整体重写 `state = { ... }`：

```ts
// src/query.ts:204
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined
  maxOutputTokensRecoveryCount: number
  hasAttemptedReactiveCompact: boolean
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<ToolUseSummaryMessage | null> | undefined
  stopHookActive: boolean | undefined
  turnCount: number                 // ← 轮数计数，从 1 开始（@276）
  transition: Continue | undefined  // 上一轮为什么 continue（仅用于测试断言）
}
```

### 1.2 主退出判据：`needsFollowUp`（= 有没有 tool_use）

`needsFollowUp` 初始化为 `false`（`@558`），**只有当 assistant 消息里含 `tool_use` block 时才被置 true**：

```ts
// src/query.ts:826-835（消费模型流事件时）
if (message.type === 'assistant') {
  assistantMessages.push(message)
  const msgToolUseBlocks = message.message.content.filter(
    content => content.type === 'tool_use',
  ) as ToolUseBlock[]
  if (msgToolUseBlocks.length > 0) {
    toolUseBlocks.push(...msgToolUseBlocks)
    needsFollowUp = true          // ← 唯一置 true 的地方（除 fallback 重置）
  }
  ...
}
```

流消费结束后，`if (!needsFollowUp)`（`@1062`）这一整块就是「模型不想再调工具了 → 准备收尾」的逻辑。**注意：这里从头到尾没有检查 `stop_reason`。** `stop_reason`（代码里叫 `lastStopReason`）只在最终 result payload 里上报（QueryEngine.ts:858/988），不参与循环控制。判据纯结构化：**模型有没有请求调用工具**。

### 1.3 全部 Terminal 退出原因（`return { reason: ... }`）

query.ts 内所有 `return` 点（grep 实测）：

| 行号 | reason | 触发条件 |
|---|---|---|
| **646** | `blocking_limit` | **发请求前**预检 token 数已到 blocking limit（会 413）。yield `PROMPT_TOO_LONG_ERROR_MESSAGE`，根本不发 API。 |
| **977** | `image_error` | 抛 `ImageSizeError` / `ImageResizeError`。 |
| **996** | `model_error` | 其它任何 API/运行时 throw（兜底 catch）。 |
| **1051** | `aborted_streaming` | 模型流式返回途中用户中断（abort signal）。 |
| **1175** | `prompt_too_long` / `image_error` | 被暂扣的 413 / media 错误，collapse-drain 与 reactive-compact 两级恢复都失败。 |
| **1182** | `prompt_too_long` | contextCollapse 暂扣了 413 但无法恢复。 |
| **1264** | `completed` | 最后一条是 API error（限流/鉴权失败等）——模型没产出有效回复，跳过 stop hooks 直接完成。 |
| **1279** | `stop_hook_prevented` | Stop hook 返回 `preventContinuation`。 |
| **1357** | `completed` | **正常收尾**：无 tool_use、stop hooks 没拦、token budget 判定 stop。 |
| **1515** | `aborted_tools` | 工具执行阶段用户中断。 |
| **1520** | `hook_stopped` | 某 PostToolUse hook 发出 `hook_stopped_continuation`。 |
| **1711** | `max_turns` | `turnCount + 1 > maxTurns`。 |

正常「跑完」= `completed`（`@1357`）。它的前置：`!needsFollowUp` 且 stop hooks 没有 block、token budget 说 stop。

### 1.4 全部「继续」路径（`state = {...}; continue`）

这些是 `while(true)` 不退出、重进下一轮的路径，`transition.reason` 标注原因：

| 行号 | transition | 含义 | 关键常量 |
|---|---|---|---|
| 1115 | `collapse_drain_retry` | 413 → 排空 context-collapse 暂存后重试 | 单发 |
| 1165 | `reactive_compact_retry` | 413/media → 反应式压缩后重试 | `hasAttemptedReactiveCompact` 守卫，最多一次 |
| 1220 | `max_output_tokens_escalate` | 命中 8k 默认输出上限 → **同一请求升到 64k 重试** | `ESCALATED_MAX_TOKENS = 64_000`（utils/context.ts:25） |
| 1251 | `max_output_tokens_recovery` | 输出被截断 → 注入「直接续写」meta 消息重试 | `MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3`（query.ts:164） |
| 1305 | `stop_hook_blocking` | Stop hook 返回 blockingErrors → 注入错误后继续，`stopHookActive = true` 防死循环 | — |
| 1340 | `token_budget_continuation` | TOKEN_BUDGET 特性：未达预算 90% → 注入 nudge 继续 | 见 1.5 |
| 1727 | `next_turn` | **正常主路径**：有 tool_use → 执行工具 → 带 tool_result 进下一轮 | — |

max_output_tokens 的两级恢复代码：

```ts
// src/query.ts:1188-1256
if (isWithheldMaxOutputTokens(lastMessage)) {
  // 第一级：8k 默认 → 64k 同请求升配重试（tengu_otk_slot_v1 开关）
  if (capEnabled && maxOutputTokensOverride === undefined && !process.env.CLAUDE_CODE_MAX_OUTPUT_TOKENS) {
    logEvent('tengu_max_tokens_escalate', { escalatedTo: ESCALATED_MAX_TOKENS }) // 64000
    state = { ...maxOutputTokensOverride: ESCALATED_MAX_TOKENS, transition:{reason:'max_output_tokens_escalate'} }
    continue
  }
  // 第二级：注入「续写」消息，最多 MAX_OUTPUT_TOKENS_RECOVERY_LIMIT(=3) 次
  if (maxOutputTokensRecoveryCount < MAX_OUTPUT_TOKENS_RECOVERY_LIMIT) {
    const recoveryMessage = createUserMessage({
      content: `Output token limit hit. Resume directly — no apology, no recap of what you were doing. `
             + `Pick up mid-thought if that is where the cut happened. Break remaining work into smaller pieces.`,
      isMeta: true })
    state = { ...maxOutputTokensRecoveryCount: maxOutputTokensRecoveryCount + 1, ... }
    continue
  }
  yield lastMessage   // 3 次耗尽 → 抛出真实错误，落到 completed
}
```

### 1.5 Token budget 提前停（TOKEN_BUDGET 特性）

`src/query/tokenBudget.ts`：

```ts
// src/query/tokenBudget.ts:3-4
const COMPLETION_THRESHOLD = 0.9      // 达到预算 90% 视为「够了」
const DIMINISHING_THRESHOLD = 500     // 每次增量 < 500 token 视为「边际递减」

// checkTokenBudget @45
const isDiminishing =
  tracker.continuationCount >= 3 &&                    // 已续跑 ≥3 次
  deltaSinceLastCheck < DIMINISHING_THRESHOLD &&
  tracker.lastDeltaTokens < DIMINISHING_THRESHOLD
if (!isDiminishing && turnTokens < budget * COMPLETION_THRESHOLD) {
  return { action: 'continue', nudgeMessage: getBudgetContinuationMessage(...) }  // 继续并推一把
}
// 否则 action:'stop'
```

即：未到预算 90% 且没有边际递减 → 注入 nudge 继续（query.ts:1316 `decision.action === 'continue'`）；否则 stop → 落到 `completed`。子代理（`agentId` 非空）直接 stop（tokenBudget.ts:51）。

### 1.6 最大轮数 `maxTurns`

- **默认无上限**：`QueryParams.maxTurns?: number`（query.ts:191），交互式 REPL 与普通 print 都不设。
- CLI 只有 `--max-turns <turns>`（main.tsx:982，**仅 `--print` 生效**，帮助文本隐藏），显式给才有值。
- 循环内强制（主路径）：

```ts
// src/query.ts:1704-1712
const nextTurnCount = turnCount + 1
if (maxTurns && nextTurnCount > maxTurns) {
  yield createAttachmentMessage({ type: 'max_turns_reached', maxTurns, turnCount: nextTurnCount })
  return { reason: 'max_turns', turnCount: nextTurnCount }
}
```
- abort 路径也补检一次（query.ts:1507-1514）。
- **各内部子例程有各自硬编码上限**（说明「无上限」只是主对话）：子代理 `forkSubagent.ts:65 maxTurns: 200`、`DreamTask MAX_TURNS = 30`、`extractMemories maxTurns: 5`、`sideQuestion maxTurns: 1`、压缩 `compact maxTurns: 1`。

### 1.7 预算耗尽（USD）——在**上一层** QueryEngine

USD 预算不在 query.ts，而在会话层 `QueryEngine.submitMessage`——它 for-await 消费 `query()` 的每条 yield，**每条消息后都检查一次**：

```ts
// src/QueryEngine.ts:972-1002
if (maxBudgetUsd !== undefined && getTotalCost() >= maxBudgetUsd) {
  ...
  yield {
    type: 'result',
    subtype: 'error_max_budget_usd',
    is_error: true,
    total_cost_usd: getTotalCost(),
    errors: [`Reached maximum budget ($${maxBudgetUsd})`],
    ...
  }
  return
}
```

同层还有 `max_turns_reached` → result `error_max_turns`（QueryEngine.ts:842-873），以及结构化输出重试上限 `MAX_STRUCTURED_OUTPUT_RETRIES`（默认 5，QueryEngine.ts:1011-1015）。CLI 入口 `--max-budget-usd`（main.tsx）。

### 1.8 用户中断

统一走 `toolUseContext.abortController.signal`，两个检查点：

```ts
// 流式阶段之后（src/query.ts:1015）
if (toolUseContext.abortController.signal.aborted) {
  // 补齐缺失的 tool_result（否则 tool_use 没配对会 400）
  if (toolUseContext.abortController.signal.reason !== 'interrupt') {
    yield createUserInterruptionMessage({ toolUse: false })   // 普通 Ctrl+C 才发中断消息
  }
  return { reason: 'aborted_streaming' }   // @1051
}

// 工具执行阶段之后（src/query.ts:1485）
if (toolUseContext.abortController.signal.aborted) {
  ...
  if (maxTurns && turnCount + 1 > maxTurns) yield max_turns_reached
  return { reason: 'aborted_tools' }       // @1515
}
```

区分 `reason === 'interrupt'`（submit-interrupt，后面紧跟排队的用户消息，不发中断提示）与普通 abort（发 `UserInterruptionMessage`）。

### 1.9 Stop hooks（用户可配置的收尾拦截）

`!needsFollowUp` 分支里调 `handleStopHooks`（query.ts:1267），返回 `{ preventContinuation, blockingErrors }`：

```ts
// src/query.ts:1278-1306
if (stopHookResult.preventContinuation) return { reason: 'stop_hook_prevented' }  // 硬停
if (stopHookResult.blockingErrors.length > 0) {
  state = { messages: [...., ...stopHookResult.blockingErrors], stopHookActive: true, ... }
  continue   // 把 hook 的反馈喂回模型，再转一圈
}
```

`stopHookActive` 守卫防止 Stop hook 无限阻断。API-error 结尾时**跳过** stop hooks（query.ts:1262），避免 error→hook→retry→error 死亡螺旋（注释原文强调）。

---

## 二、Codex（Rust）

### 2.1 三层循环（由外到内）

Codex 的 agent loop 是**三层嵌套**：

1. **提交泵**：`core/src/session/handlers.rs:714` `submission_loop()` — `while let Ok(sub) = rx_sub.recv().await`，只有 `Op::Shutdown` 能退出。分发 `Op::UserInput`（起任务）、`Op::Interrupt`（中断）等。
2. **任务循环**：`core/src/tasks/regular.rs:73` `RegularTask::run` 里的 `loop {}` — 跑一次 `run_turn`，若期间用户又排队了输入（steer）则再跑一次。
3. **★ turn 循环**：`core/src/session/turn.rs:226` `run_turn` 里的 `loop {}` — **真正的 agent 主循环（调模型 → 跑工具 → 再调模型）**。

任务层：

```rust
// core/src/tasks/regular.rs:73-89
loop {
    let last_agent_message = run_turn(Arc::clone(&sess), Arc::clone(&ctx), ...,
                                      next_input, prewarmed_client_session.take(),
                                      cancellation_token.child_token()).await?;   // ← ? 让 TurnAborted 直接冒泡
    if !sess.input_queue.has_pending_input(&sess.active_turn).await {
        return Ok(last_agent_message);     // 无排队输入 → 任务结束
    }
    next_input = Vec::new();               // 有排队输入 → 再跑一个 turn 消费它
}
```

### 2.2 主退出判据：`needs_follow_up`（= 有没有 tool call）

turn 循环每轮拿到 `SamplingRequestResult { needs_follow_up, last_agent_message }`，然后：

```rust
// core/src/session/turn.rs:299-418（节选）
let SamplingRequestResult { needs_follow_up: model_needs_follow_up, last_agent_message: ... } = sampling_request_output;
let has_pending_input = sess.input_queue.has_pending_input(&sess.active_turn).await;
let needs_follow_up = model_needs_follow_up || has_pending_input;     // ← :319
let token_limit_reached = token_status.token_limit_reached;

// 需要继续 且 (模型请求了新窗口 或 到 token 上限) → 自动压缩后 continue
if needs_follow_up && (sess.take_new_context_window_request().await || token_limit_reached) {   // :347
    run_auto_compact(...).await?;      // 压缩，不停止
    continue;                          // :370
}

if !needs_follow_up {                  // :373 ← 主退出分支
    last_agent_message = sampling_request_last_agent_message;
    let stop_outcome = run_turn_stop_hooks(&sess, &turn_context, stop_hook_active, ...).await;
    if stop_outcome.should_block {     // stop hook 要求继续
        if let Some(hook_prompt_message) = build_hook_prompt_message(...) {
            sess.record_response_item_and_emit_turn_item(&turn_context, hook_prompt_message).await;
            stop_hook_active = true;
            continue;                  // :392
        }
    }
    if stop_outcome.should_stop { break; }     // :404 硬停
    run_legacy_after_agent_hook(...).await;
    break;                             // :416 正常收尾
}
continue;                              // :418 有 tool call → 再转一圈
```

`model_needs_follow_up` 的真正来源在 `stream_events_utils.rs`——**模型这一条输出是不是 tool call**：

```rust
// core/src/stream_events_utils.rs:327-357  handle_output_item_done()
match ToolRouter::build_tool_call(item.clone()) {
    // 模型发起了 tool call：记录、持久化、排队执行
    Ok(Some(call)) => {
        ...
        let tool_future = Box::pin(ctx.tool_runtime.clone().handle_tool_call(call, cancellation_token));
        output.needs_follow_up = true;      // ← :356 有 tool call = 要 follow up
        output.tool_future = Some(tool_future);
    }
    // 没有 tool call：把消息/推理收成 turn item，标记完成（不设 needs_follow_up）
    Ok(None) => { ... output.last_agent_message = ...; }
    // 工具被拒/直接答复：也要 follow up
    Err(FunctionCallError::RespondToModel(message)) => { output.needs_follow_up = true; }  // :412
    Err(FunctionCallError::Fatal(message)) => return Err(CodexErr::Fatal(message)),
}
```

在 `try_run_sampling_request` 里累加，并处理流的 `Completed` 事件：

```rust
// core/src/session/turn.rs:2134
needs_follow_up |= output_result.needs_follow_up;
...
// core/src/session/turn.rs:2278-2304  ResponseEvent::Completed
ResponseEvent::Completed { token_usage, end_turn, .. } => {
    ...
    if let Some(false) = end_turn {     // ← :2298 服务端明确说「没结束」
        needs_follow_up = true;         // 即使没 tool call 也强制继续
    }
    break Ok(SamplingRequestResult { needs_follow_up, last_agent_message });   // :2301
}
```

**这就是 Codex 与 CC 的一个关键区别**：Codex 除了「有没有 tool call」，**还尊重服务端 `response.completed` 里的 `end_turn` 字段**（`client.rs:2001/2030` 从 SSE 透传）。`end_turn == Some(false)` 是一个「服务端让你继续」的显式覆盖信号。但它只用来**强制继续**，并没有「必须 `end_turn == true` 才能停」的逻辑——默认停止仍由「无 tool call」决定。

### 2.3 没有最大轮数上限（重点）

`grep -rn "max_turns\|MAX_TURNS\|max_iterations\|turn_limit" codex-rs/core/src`（排除测试）**零命中**。整个 turn 循环**无轮数上限**。作者的设计意图写在注释里：

```rust
// core/src/session/turn.rs:346
// as long as compaction works well in getting us way below the token limit,
// we shouldn't worry about being in an infinite loop.
```

即：**用「压缩把上下文压回安全线」来兜底，而不是用轮数硬闸**。

### 2.4 上下文 / token 上限：压缩而非停止

`token_limit_reached` 来自 `context_window.rs`：

```rust
// core/src/session/context_window.rs:65-71
let full_context_window_limit_reached =
    full_context_window_limit.is_some_and(|limit| active_context_tokens >= limit);
let token_limit_reached = auto_compact_scope_limit
    .is_some_and(|limit| auto_compact_scope_tokens >= limit)     // 到自动压缩阈值
    || full_context_window_limit_reached;                        // 或塞满整个上下文窗
```

阈值来自 `models-manager/models.json` 的 `auto_compact_token_limit`（或 `model_info` fallback）。实测 shipped `models.json` 里**所有模型 `auto_compact_token_limit` 都是 `null`**，于是回退到 `context_window`：`gpt-5.6-*` 系列 **372000**、`gpt-5.x` 系列 **272000**（model_info.rs:151 默认值 272_000）。到限时是 `run_auto_compact(...) → continue`（turn.rs:350-370），**压缩后继续，不退出**。所以 Codex 的「预算耗尽」不停循环——它压缩。

### 2.5 预算 / 用量耗尽怎么退出

Codex 客户端**没有** USD 预算闸。真正的「预算耗尽」是**服务端**下发的用量上限，在 `run_sampling_request` 里被识别为错误并冒泡：

```rust
// core/src/session/turn.rs:1174-1184
Err(CodexErr::ContextWindowExceeded) => {
    sess.set_total_tokens_full(&turn_context).await;
    return Err(CodexErr::ContextWindowExceeded);        // 上下文超限
}
Err(CodexErr::UsageLimitReached(e)) => {                 // ← 用量/额度耗尽
    if let Some(rate_limits) = e.rate_limits.clone() {
        sess.update_rate_limits(&turn_context, *rate_limits).await;
    }
    return Err(CodexErr::UsageLimitReached(e));
}
```

冒泡到 turn 循环的错误分支，发一个 Error 事件后 `break`，**留给用户继续对话**：

```rust
// core/src/session/turn.rs:446-456
Err(e) => {
    info!("Turn error: {e:#}");
    let error = e.to_codex_protocol_error();
    sess.emit_turn_error_lifecycle(turn_context.as_ref(), error.clone()).await;
    sess.track_turn_codex_error(turn_context.as_ref(), &e);
    sess.send_event(&turn_context, EventMsg::Error(e.to_error_event(None))).await;
    break;   // let the user continue the conversation
}
```

另外 `token_budget::maybe_record`（turn.rs:339）只是**记录** `tokens_until_compaction` 供遥测/提醒，不参与停止。

### 2.6 用户中断：硬 abort

`Op::Interrupt` → `interrupt()` → `interrupt_task()` → `abort_all_tasks(TurnAbortReason::Interrupted)`：

```rust
// core/src/session/handlers.rs:726
Op::Interrupt => { interrupt(&sess).await; false }
// core/src/session/handlers.rs:63
pub async fn interrupt(sess: &Arc<Session>) { sess.interrupt_task().await; }
// core/src/session/mod.rs:3950-3957
pub async fn interrupt_task(self: &Arc<Self>) {
    info!("interrupt received: abort current task, if any");
    let had_active_turn = self.active_turn.lock().await.is_some();
    self.abort_all_tasks(TurnAbortReason::Interrupted).await;   // ← 触发 CancellationToken
    if !had_active_turn { self.cancel_mcp_startup().await; }
}
```

`abort_all_tasks` 触发的 `CancellationToken` 让正在消费模型流的 `.or_cancel(&cancellation_token)` 返回 `Cancelled`：

```rust
// core/src/session/turn.rs:2018-2026
let event = match stream.next().instrument(...).or_cancel(&cancellation_token).await {
    Ok(event) => event,
    Err(codex_async_utils::CancelErr::Cancelled) => break Err(CodexErr::TurnAborted),   // :2025
};
// turn 循环里：
// core/src/session/turn.rs:420-421
Err(err @ CodexErr::TurnAborted) => { return Err(err); }   // 直接返回 Err，向上冒泡
```

`TurnAborted` 经 `run_turn` 返回 → `regular.rs:83` 的 `?` 冒泡 → 任务结束。**与 CC 不同，Codex 的中断不是一个「优雅的 Terminal reason」，而是一个 `Err`（硬 abort）**。`run_pre_sampling_compact`、`run_auto_compact` 里也都单独判 `matches!(err, CodexErr::TurnAborted)` 提前 return（turn.rs:158-160, 361-363）。

### 2.7 其它退出/继续分支小结（turn.rs 循环）

| turn.rs 行 | 行为 | 说明 |
|---|---|---|
| 237 | `break` | pending input 的 hook 记录失败 |
| 347-371 | `continue` | needs_follow_up 且到 token 上限 → 自动压缩后继续 |
| 373-416 | `break`（或 continue） | 无 follow_up → stop hook（block→continue / stop→break）→ 收尾 break |
| 418 | `continue` | 有 follow_up（tool call）→ 再转一圈 |
| 420-421 | `return Err` | TurnAborted（中断） |
| 423-444 | `continue` 或 `break` | InvalidImageRequest：能净化则 continue，否则 break |
| 446-456 | `break` | 其它错误（含 UsageLimitReached / ContextWindowExceeded 冒泡上来的） |

---

## 三、对比：两者的取舍差异

| 维度 | ClaudeCode | Codex |
|---|---|---|
| 主循环位置 | `query.ts:307` `while(true)`（单层，外面套 QueryEngine.submitMessage 消费） | `turn.rs:226` `loop`（三层：submission_loop → RegularTask → run_turn） |
| **主退出判据** | `!needsFollowUp`（assistant 消息无 tool_use，query.ts:1062） | `!needs_follow_up`（无 tool call，turn.rs:373） |
| 是否看 `stop_reason=="end_turn"` | **否**，完全忽略（stop_reason 只进 result payload） | **否**（但额外尊重服务端 `end_turn: false` 作为「强制继续」覆盖，turn.rs:2298） |
| 退出原因表达 | 富枚举 `Terminal`（11 个 reason 字符串），喂给 SDK result 协议 | `run_turn` 返回 `Option<String>` + `break`/`Err`，语义靠错误类型与事件 |
| 最大轮数上限 | **可选**：`--max-turns`（仅 print），默认无；子例程各有硬编码（子代理 200 / dream 30 / extract 5 / sideQuestion 1 / compact 1） | **完全没有**，靠压缩兜底防失控 |
| 上下文到限 | 微压缩/自动压缩/reactive-compact/collapse 多级，恢复失败才 `prompt_too_long` 退出 | `token_limit_reached` → `run_auto_compact` → continue（压缩不退出）；真超了服务端返回 `ContextWindowExceeded` 冒泡 break |
| 预算耗尽 | 客户端 USD 闸：`QueryEngine.ts:972 getTotalCost() >= maxBudgetUsd` → `error_max_budget_usd` | 无客户端闸；服务端 `UsageLimitReached` → 发 Error 事件 → break（turn.rs:1178, 446） |
| 输出被截断恢复 | 8k→64k 升配（`ESCALATED_MAX_TOKENS=64000`）+ 最多 3 次续写（`MAX_OUTPUT_TOKENS_RECOVERY_LIMIT=3`） | 无对应显式机制（依赖服务端） |
| 用户中断 | 优雅：`abortController.signal` → `aborted_streaming` / `aborted_tools` Terminal，补齐 tool_result | 硬 abort：CancellationToken → `Err(CodexErr::TurnAborted)` 冒泡 |
| Stop hook | `preventContinuation`→`stop_hook_prevented`；`blockingErrors`→注入继续（`stopHookActive` 防死循环） | `should_stop`→break；`should_block`→注入 hook prompt 继续（`stop_hook_active` 同款守卫） |
| Token budget 提前停 | 有：达预算 90% 或边际递减(≥3 次且 <500 token) → stop（tokenBudget.ts） | 只记录 `tokens_until_compaction`，不停 |

### 为什么这么设计（取舍）

- **ClaudeCode 叠了一堆客户端硬闸**（maxTurns / USD 预算 / 结构化输出重试 / 输出截断升配），因为它要同时服务 **headless / SDK / 子代理** 这些「无人看管、按 token 计费」的场景——跑飞了要真金白银，必须有确定性的兜底停止点。富枚举的 `Terminal` 直接对应 SDK 的 result subtype（`error_max_turns` / `error_max_budget_usd` / `success` …），是给编程调用方消费的契约。中断做成优雅 Terminal，也是为了让 SDK 拿到干净的、tool_use 已配对的消息流。

- **Codex 更「服务端权威」**：终止判据同样是「无 tool call」，但把「要不要继续」「额度够不够」这类判断更多交给服务端信号（`end_turn`、`UsageLimitReached`、`ContextWindowExceeded`），客户端不设轮数上限，用**压缩**这一条护栏保证不会因上下文爆炸而失控。这让长自主编码会话可以一直跑下去（符合其 CLI 定位），代价是「防失控」高度依赖压缩质量与服务端约束。中断做成硬 `Err(TurnAborted)`，是 Rust 惯用的取消传播方式（`?` + CancellationToken），简单直接。

### 两者的共识

1. **都不用 `stop_reason == "end_turn"` 当主判据**——都看「模型这一轮有没有请求调用工具」这个结构化信号（变量名都叫 `needs_follow_up`）。
2. **都跑 Stop hook**，且都用「block→注入反馈继续 / stop→退出」的二元语义，都有 `stopHookActive` / `stop_hook_active` 守卫防止 hook 无限阻断。
3. **都把 API/模型错误与「正常收尾」分开**：错误结尾不跑收尾 hook（CC 明确注释是防死亡螺旋；Codex 走独立 Err 分支 break）。
