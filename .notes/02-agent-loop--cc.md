# 02 · Agent Loop（主循环）— ClaudeCode 源码深挖

> 仓库：`/home/lsy/project_set/playground/WTFisHarness/claudecode-src`
> 核心文件：`src/query.ts`（1,729 行）
> 所有行号基于当前 checkout。

---

## 0. 一句话结论

主循环是 **一个 `async function*` + 一个 `while (true)`**，不是递归、不是状态机类、不是 actor。
它把「模型输出 → 工具执行 → observation → 下一轮」全部编码成 **generator 的 yield 流** + **一个可变的 `State` 结构体在 7 个 `continue` 站点整体重写**。
终止靠 `return { reason: ... }`（12 个退出点），流式贯穿全程，工具调用有两套并发实现（批处理 `runTools` / 流式 `StreamingToolExecutor`）。

---

## 1. 三层调用栈：谁在跑循环

```
交互式：  screens/REPL.tsx:2825  for await (const event of query({...})) → onQueryEvent(event)
SDK/-p： QueryEngine.ts:675     for await (const message of query({...})) → 转 SDKMessage
子代理：  tools/AgentTool/runAgent.ts:748  for await (const message of query({...}))
                        ↓ 三者共用
             query.ts:219  export async function* query()
                        ↓
             query.ts:241  async function* queryLoop()   ← 真正的 while(true) @ 307
```

三条路径**共用同一个 `queryLoop`**。子代理不是另一套循环，就是 `query()` 递归调用自己（`AgentTool.call()` → `runAgent()` → `query()`），只是换了 `querySource`、`agentId`、`maxTurns` 和一套裁剪过的 tools。

`query()` 本身只是个薄壳，负责 command lifecycle 通知（`src/query.ts:219-239`）：

```ts
// src/query.ts:219
export async function* query(
  params: QueryParams,
): AsyncGenerator<
  StreamEvent | RequestStartEvent | Message | TombstoneMessage | ToolUseSummaryMessage,
  Terminal
> {
  const consumedCommandUuids: string[] = []
  const terminal = yield* queryLoop(params, consumedCommandUuids)
  // Only reached if queryLoop returned normally. Skipped on throw (error
  // propagates through yield*) and on .return() (Return completion closes
  // both generators). This gives the same asymmetric started-without-completed
  // signal as print.ts's drainCommandQueue when the turn fails.
  for (const uuid of consumedCommandUuids) {
    notifyCommandLifecycle(uuid, 'completed')
  }
  return terminal
}
```

注意 generator 的**返回类型是二元的**：`yield` 出去的是消息流（给 UI / SDK / transcript），`return` 出去的是 `Terminal`（退出理由，给调用方做决策）。这是整个设计的关键——**副作用（消息）走 yield，控制流（终止）走 return**。

---

## 2. 循环的输入契约与状态

### 2.1 `QueryParams`（不可变输入）— `src/query.ts:181-199`

```ts
// src/query.ts:181
export type QueryParams = {
  messages: Message[]
  systemPrompt: SystemPrompt
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  canUseTool: CanUseToolFn
  toolUseContext: ToolUseContext
  fallbackModel?: string
  querySource: QuerySource
  maxOutputTokensOverride?: number
  maxTurns?: number
  skipCacheWrite?: boolean
  // API task_budget (output_config.task_budget, beta task-budgets-2026-03-13).
  // Distinct from the tokenBudget +500k auto-continue feature. `total` is the
  // budget for the whole agentic turn; `remaining` is computed per iteration
  // from cumulative API usage. See configureTaskBudgetParams in claude.ts.
  taskBudget?: { total: number }
  deps?: QueryDeps
}
```

### 2.2 `State`（跨迭代可变状态）— `src/query.ts:204-217`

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
  turnCount: number
  // Why the previous iteration continued. Undefined on first iteration.
  // Lets tests assert recovery paths fired without inspecting message contents.
  transition: Continue | undefined
}
```

**这是全部的循环状态。** 10 个字段，没有别的。初始化在 `src/query.ts:268-279`（`turnCount: 1`）。

作者的注释直接说明了设计意图（`src/query.ts:265-267`）：

```
// Mutable cross-iteration state. The loop body destructures this at the top
// of each iteration so reads stay bare-name (`messages`, `toolUseContext`).
// Continue sites write `state = { ... }` instead of 9 separate assignments.
```

也就是说：**每个 `continue` 之前必须整体重建 `State` 对象**，不允许零散赋值。这强制了「每个继续路径都要显式声明 10 个字段各自的去向」——是一种手写的、类型强制的 reducer。

### 2.3 循环外的三个局部量

| 变量 | 行号 | 说明 |
|---|---|---|
| `budgetTracker` | 280 | `feature('TOKEN_BUDGET')` 时的 `createBudgetTracker()` |
| `taskBudgetRemaining` | 291 | 故意**不放进 State**，注释明说是「避免动 7 个 continue 站点」 |
| `config` | 295 | `buildQueryConfig()`，入口快照一次 env/statsig |
| `pendingMemoryPrefetch` | 301 | `using` 声明（显式资源管理），generator 任何退出路径都会 dispose |

`taskBudgetRemaining` 那段注释是全文件最能说明工程取舍的（`src/query.ts:282-291`）：

```
// task_budget.remaining tracking across compaction boundaries. Undefined
// until first compact fires — while context is uncompacted the server can
// see the full history and handles the countdown from {total} itself (see
// api/api/sampling/prompt/renderer.py:292). After a compact, the server sees
// only the summary and would under-count spend; remaining tells it the
// pre-compact final window that got summarized away.
```

（注意它引用了服务端 Python 文件的行号 —— 泄露了 API 侧代码路径 `api/api/sampling/prompt/renderer.py:292`。）

### 2.4 依赖注入 — `src/query/deps.ts:21-40`

```ts
// src/query/deps.ts:21
export type QueryDeps = {
  // -- model
  callModel: typeof queryModelWithStreaming
  // -- compaction
  microcompact: typeof microcompactMessages
  autocompact: typeof autoCompactIfNeeded
  // -- platform
  uuid: () => string
}

export function productionDeps(): QueryDeps {
  return {
    callModel: queryModelWithStreaming,
    microcompact: microcompactMessages,
    autocompact: autoCompactIfNeeded,
    uuid: randomUUID,
  }
}
```

只有 4 个注入点，注释坦白说「Scope is intentionally narrow (4 deps) to prove the pattern」。`runTools` / `handleStopHooks` / `logEvent` **还是硬依赖**（`src/query/deps.ts:19-20` 的 TODO）。所以循环的可测性是「模型和压缩可 mock，工具执行不可 mock」。

### 2.5 配置快照 — `src/query/config.ts:29-46`

```ts
// src/query/config.ts:29
export function buildQueryConfig(): QueryConfig {
  return {
    sessionId: getSessionId(),
    gates: {
      streamingToolExecution: checkStatsigFeatureGate_CACHED_MAY_BE_STALE(
        'tengu_streaming_tool_execution2',
      ),
      emitToolUseSummaries: isEnvTruthy(process.env.CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES),
      isAnt: process.env.USER_TYPE === 'ant',
      fastModeEnabled: !isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_FAST_MODE),
    },
  }
}
```

注释说明为什么 `feature()` 门控**故意排除**在外：`feature()` 是 bun 的编译期 tree-shaking 边界，必须内联在守卫处才能 DCE。

---

## 3. 一轮迭代的完整数据流（14 个阶段）

按 `src/query.ts:307`（`while (true)`）内的执行顺序：

### 阶段 1｜解构 State + 起 skill prefetch（311-335）
`toolUseContext` 是唯一一个在迭代内会被重新赋值的（用 `let`），其余全部 `const`。
`skillPrefetch?.startSkillDiscoveryPrefetch(...)` **不 await**，让技能发现跟模型流式并行跑（`src/query.ts:331`）。

### 阶段 2｜发 `stream_request_start`（337）
```ts
yield { type: 'stream_request_start' }
```
这是 UI 侧「开始转圈」的信号。

### 阶段 3｜queryTracking 链路追踪（347-363）
```ts
// src/query.ts:347
const queryTracking = toolUseContext.queryTracking
  ? { chainId: toolUseContext.queryTracking.chainId,
      depth: toolUseContext.queryTracking.depth + 1 }
  : { chainId: deps.uuid(), depth: 0 }
```
`depth` **每轮迭代 +1**，且沿子代理继承 —— 所以它同时编码了「第几轮」和「第几层嵌套」。所有 analytics 事件都带 `queryChainId` / `queryDepth`。

### 阶段 4｜裁到 compact boundary 之后（365）
```ts
let messagesForQuery = [...getMessagesAfterCompactBoundary(messages)]
```
**注意 `messages` 和 `messagesForQuery` 是两个东西**：前者是完整历史，后者是本轮真正发给 API 的窗口。

### 阶段 5｜工具结果预算 `applyToolResultBudget`（379-394）
在 microcompact **之前**跑。按 `maxResultSizeChars` 对聚合的 tool_result 体积做限制，超了就替换内容并（可选）落盘记录。持久化条件（`src/query.ts:376-378`）：

```ts
const persistReplacements =
  querySource.startsWith('agent:') ||
  querySource.startsWith('repl_main_thread')
```

### 阶段 6｜压缩三连（396-447）— **不互斥，顺序执行**
1. **snip**（`feature('HISTORY_SNIP')`，401-410）：`snipCompactIfNeeded()`，返回 `tokensFreed`，会 yield 一个 boundaryMessage。
2. **microcompact**（412-426）：`deps.microcompact(...)`，只清空老的 tool_result 内容，保住 prompt cache。`CACHED_MICROCOMPACT` 时把 boundary message **推迟到 API 响应后**再发（要用真实的 `cache_deleted_input_tokens`）。
3. **contextCollapse**（440-447，`feature('CONTEXT_COLLAPSE')`）：注释明说「Runs BEFORE autocompact so that if collapse gets us under the autocompact threshold, autocompact is a no-op and we keep granular context instead of a single summary」。
4. **autocompact**（453-543）：`deps.autocompact(...)`。成功后 `buildPostCompactMessages()` 的结果**逐条 yield**，然后 `messagesForQuery = postCompactMessages` —— 注意是**本轮继续用新消息，不是 continue 重开一轮**。

`snipTokensFreed` 一路被传给 autocompact，理由（`src/query.ts:397-399`）：
```
// snipTokensFreed is plumbed to autocompact so its threshold check reflects
// what snip removed; tokenCountWithEstimation alone can't see it (reads usage
// from the protected-tail assistant, which survives snip unchanged).
```

autocompact 失败时会传播 `consecutiveFailures` 做熔断（`src/query.ts:536-543`）；熔断阈值 `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3`（`src/services/compact/autoCompact.ts:68`），注释里给了 BQ 数据：「1,279 sessions had 50+ consecutive failures (up to 3,272) in a single session, wasting ~250K API calls/day globally」。

### 阶段 7｜阻塞限位（615-648）— **本轮可能直接终止**
只在 autocompact **关闭**时生效（给用户留手动 `/compact` 的空间）：

```ts
// src/query.ts:637
const { isAtBlockingLimit } = calculateTokenWarningState(
  tokenCountWithEstimation(messagesForQuery) - snipTokensFreed,
  toolUseContext.options.mainLoopModel,
)
if (isAtBlockingLimit) {
  yield createAssistantAPIErrorMessage({
    content: PROMPT_TOO_LONG_ERROR_MESSAGE,
    error: 'invalid_request',
  })
  return { reason: 'blocking_limit' }   // ← 终止 #1
}
```

四个 skip 条件（629-635）：刚压缩过 / `querySource` 是 `compact` 或 `session_memory`（forked agent 会死锁）/ reactiveCompact 开着 / collapse 接管。相关常量在 `src/services/compact/autoCompact.ts:62-65`：
`AUTOCOMPACT_BUFFER_TOKENS = 13_000`、`WARNING_THRESHOLD_BUFFER_TOKENS = 20_000`、`ERROR_THRESHOLD_BUFFER_TOKENS = 20_000`、`MANUAL_COMPACT_BUFFER_TOKENS = 3_000`。

### 阶段 8｜调模型（650-954）— **双层重试循环**

外层 `while (attemptWithFallback)`（654），内层 `for await (const message of deps.callModel({...}))`（659）。

`deps.callModel` = `queryModelWithStreaming`（`src/services/api/claude.ts:752`），它是 **AsyncGenerator**，yield 三类东西：
- `StreamEvent`（每个 SSE part 一个，`src/services/api/claude.ts:2300`）
- `AssistantMessage`（**每个 `content_block_stop` 一个**，`src/services/api/claude.ts:2203-2204`）
- `SystemAPIErrorMessage`

**极其关键的一点**：一次 API 响应里如果有 3 个 tool_use block，`claude.ts` 会 yield **3 个独立的 AssistantMessage**，而不是 1 个带 3 个 block 的消息。所以循环里的 `assistantMessages: AssistantMessage[]`（551）是「本轮 API 响应的所有 content block」，`toolUseBlocks: ToolUseBlock[]`（557）是它们里面所有的 tool_use。

流式循环体里干 5 件事：
1. **fallback 清场**（712-741）：`streamingFallbackOccured` 时把已 yield 的 assistant 消息全部发 tombstone 撤回（因为 thinking block 的签名失效了），清空四个累加器，重建 executor。
2. **backfill 克隆**（742-787）：`tool.backfillObservableInput()` 只对 yield 出去的克隆生效，**原 message 不动** —— 因为它要回流给 API，改一个字节就破坏 prompt cache。
3. **withhold 可恢复错误**（788-825）：prompt-too-long / media-size / max-output-tokens 这三类错误 **不 yield 给下游**，只 push 进 `assistantMessages`，等恢复逻辑判断完再决定要不要暴露。理由（788-793）：SDK 消费者（cowork/desktop）看到任何 `error` 字段就终止会话，「the recovery loop keeps running but nobody is listening」。
4. **累加 tool_use**（826-845）：`needsFollowUp = true` 是**唯一的「循环要继续」信号**（注释 553-556 明说 `stop_reason === 'tool_use'` 不可靠）。
5. **流式喂给 StreamingToolExecutor**（837-862）：tool_use block 一到就 `addTool()`，然后立刻 `getCompletedResults()` 把已完成的结果 yield 出去 —— **模型还在流式输出时，前面的工具已经在跑了**。

`catch (innerError)`（893-953）：只处理 `FallbackTriggeredError` —— 切模型、清空累加器、`yieldMissingToolResultBlocks()` 补上孤儿 tool_result、ant 用户还要 `stripSignatureBlocks()`（因为 thinking 签名是绑模型的，capybara 的签名喂给 opus 会 400），然后 `continue` 重试外层。

外层 `catch (error)`（955-997）：三个分支
- ImageSizeError / ImageResizeError → `return { reason: 'image_error' }`（终止 #2）
- 其他 → 补 tool_result、yield 错误消息、`logAntError`、`return { reason: 'model_error', error }`（终止 #3）

### 阶段 9｜post-sampling hooks（999-1009）
`void executePostSamplingHooks(...)` —— **不 await**，fire-and-forget。

### 阶段 10｜abort 检查 #1（1015-1052）
流式期间被中断。如果有 `streamingToolExecutor`，必须消费 `getRemainingResults()` 让它给排队中/执行中的工具生成合成 tool_result（否则 tool_use 没有配对的 tool_result，下次请求直接 400）。
`signal.reason !== 'interrupt'` 时才发中断消息（submit-interrupt 后面跟着用户新消息，不需要）。
→ `return { reason: 'aborted_streaming' }`（终止 #4）

### 阶段 11｜`!needsFollowUp` 分支（1062-1358）— **没有工具调用 = 本轮可能结束**

这是整个循环最密的一段，5 个恢复通道依次尝试：

**(a) prompt-too-long 恢复**（1070-1183）
```ts
const isWithheld413 = lastMessage?.type === 'assistant'
  && lastMessage.isApiErrorMessage
  && isPromptTooLongMessage(lastMessage)
```
- 先试 collapse drain（1089-1117）：`contextCollapse.recoverFromOverflow()`，靠 `state.transition?.reason !== 'collapse_drain_retry'` 做单次守卫 → `continue`（transition: `collapse_drain_retry`）
- 再试 reactive compact（1119-1166）：`tryReactiveCompact()`，靠 `hasAttemptedReactiveCompact` 守卫 → `continue`（transition: `reactive_compact_retry`）
- 都不行 → `yield lastMessage` + `executeStopFailureHooks` + `return { reason: 'prompt_too_long' }`（终止 #5/#6）

注释解释了为什么**不能 fall through 到 stop hooks**（1168-1172）：
```
// Running stop hooks on prompt-too-long creates a death spiral:
// error → hook blocking → retry → error → … (the hook injects more tokens each cycle).
```

**(b) max_output_tokens 恢复**（1188-1256）—— 两级
- 一级：**escalate**。如果用的是默认 8k 上限，重试同一个请求但把上限提到 `ESCALATED_MAX_TOKENS = 64_000`（`src/utils/context.ts:25`）。门控 `getFeatureValue_CACHED_MAY_BE_STALE('tengu_otk_slot_v1', false)`（3P 默认 false，Bedrock/Vertex 未验证）→ `continue`（transition: `max_output_tokens_escalate`）
- 二级：**注入续写消息**，最多 `MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3` 次（`src/query.ts:164`）：
```ts
// src/query.ts:1224
const recoveryMessage = createUserMessage({
  content:
    `Output token limit hit. Resume directly — no apology, no recap of what you were doing. ` +
    `Pick up mid-thought if that is where the cut happened. Break remaining work into smaller pieces.`,
  isMeta: true,
})
```
→ `continue`（transition: `max_output_tokens_recovery`，attempt +1）
- 3 次用完 → `yield lastMessage`，落到下面

**(c) API 错误短路**（1262-1265）：`lastMessage?.isApiErrorMessage` → `return { reason: 'completed' }`（终止 #7）。同样是防死循环。

**(d) Stop hooks**（1267-1306）：`yield* handleStopHooks(...)`（`src/query/stopHooks.ts:65`）
- `preventContinuation` → `return { reason: 'stop_hook_prevented' }`（终止 #8）
- `blockingErrors.length > 0` → 把错误当 user message 追加进历史，`stopHookActive: true`，`continue`（transition: `stop_hook_blocking`）。这里有个血泪注释（1292-1296）：
```
// Preserve the reactive compact guard — if compact already ran and
// couldn't recover from prompt-too-long, retrying after a stop-hook
// blocking error will produce the same result. Resetting to false
// here caused an infinite loop: compact → still too long → error →
// stop hook blocking → compact → … burning thousands of API calls.
```

**(e) Token budget 续跑**（1308-1355，`feature('TOKEN_BUDGET')`）：`checkTokenBudget()`（`src/query/tokenBudget.ts:45`）
```ts
// src/query/tokenBudget.ts:3
const COMPLETION_THRESHOLD = 0.9
const DIMINISHING_THRESHOLD = 500
```
逻辑：如果本轮输出 token < budget × 0.9 且不是「收益递减」（连续续跑 ≥3 次且最近两次增量都 < 500 token），就注入一条 nudge message 继续跑 → `continue`（transition: `token_budget_continuation`）。子代理（`agentId` 存在）直接 stop。

**(f) 全部通过** → `return { reason: 'completed' }`（终止 #9，`src/query.ts:1357`）

### 阶段 12｜工具执行（1360-1409）
```ts
// src/query.ts:1380
const toolUpdates = streamingToolExecutor
  ? streamingToolExecutor.getRemainingResults()
  : runTools(toolUseBlocks, assistantMessages, canUseTool, toolUseContext)

for await (const update of toolUpdates) {
  if (update.message) {
    yield update.message
    if (update.message.type === 'attachment' &&
        update.message.attachment.type === 'hook_stopped_continuation') {
      shouldPreventContinuation = true
    }
    toolResults.push(
      ...normalizeMessagesForAPI([update.message], toolUseContext.options.tools)
        .filter(_ => _.type === 'user'),
    )
  }
  if (update.newContext) {
    updatedToolUseContext = { ...update.newContext, queryTracking }
  }
}
```
两条路径**同一个消费接口**（AsyncGenerator of `{message?, newContext?}`）。工具可以**修改 ToolUseContext**（`contextModifier`）—— 比如 ExitPlanMode 改权限模式。

### 阶段 13｜tool use summary（1411-1482）
`config.gates.emitToolUseSummaries`（env `CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES`）时，起一个 **Haiku 调用**总结这批工具做了什么，**不 await**，Promise 存进 `nextPendingToolUseSummary` 传给下一轮 —— 下一轮在阶段 10 之后（`src/query.ts:1055-1060`）才 await 它。注释：「haiku (~1s) resolved during model streaming (5-30s)」。子代理跳过（不上移动端 UI）。

### 阶段 14｜abort #2 / hook stop / 收尾（1484-1727）
- abort during tools → `return { reason: 'aborted_tools' }`（终止 #10，1515）
- `shouldPreventContinuation` → `return { reason: 'hook_stopped' }`（终止 #11，1520）
- 排空消息队列（1566-1578）：`getCommandsByMaxPriority(sleepRan ? 'later' : 'next')`。**agent scoping**：主线程只取 `agentId === undefined`，子代理只取 `mode === 'task-notification' && cmd.agentId === currentAgentId`。
- `getAttachmentMessages(...)`（1580-1590）：文件变更、队列命令、IDE diagnostics 等 attachment，全部 push 进 `toolResults`
- 消费 memory prefetch（1599-1614）：**只在已 settled 时消费，绝不阻塞**（`settledAt !== null`），没好就下一轮再试
- 消费 skill prefetch（1620-1628）
- `refreshTools()`（1660-1671）：让**中途连上的 MCP server** 的工具在下一轮可见
- maxTurns 检查（1705-1712）→ `return { reason: 'max_turns', turnCount }`（终止 #12）
- **重建 State，`continue`**（1715-1727）：

```ts
// src/query.ts:1715
const next: State = {
  messages: [...messagesForQuery, ...assistantMessages, ...toolResults],
  toolUseContext: toolUseContextWithQueryTracking,
  autoCompactTracking: tracking,
  turnCount: nextTurnCount,
  maxOutputTokensRecoveryCount: 0,
  hasAttemptedReactiveCompact: false,
  pendingToolUseSummary: nextPendingToolUseSummary,
  maxOutputTokensOverride: undefined,
  stopHookActive,
  transition: { reason: 'next_turn' },
}
state = next
```

**这就是 observation 回灌**：`messages = 上轮窗口 + 本轮所有 assistant 块 + 本轮所有 tool_result/attachment`。

---

## 4. 状态机：不是显式的，是「12 个 return + 7 个 continue」

代码里**没有 `enum State` / `switch (state)`**。状态机是隐式的，由两个 union 类型编码：

### 4.1 终止理由 `Terminal`（12 个 return 站点）

| 行号 | reason | 触发条件 |
|---|---|---|
| 646 | `blocking_limit` | autocompact 关闭 + 超硬限位 |
| 977 | `image_error` | ImageSizeError / ImageResizeError |
| 996 | `model_error` | callModel 抛异常（带 `error` 字段） |
| 1051 | `aborted_streaming` | 流式期间 abort |
| 1175 | `image_error` / `prompt_too_long` | 媒体/413 恢复失败 |
| 1182 | `prompt_too_long` | collapse 无法恢复 |
| 1264 | `completed` | 最后一条是 API 错误（短路） |
| 1279 | `stop_hook_prevented` | Stop hook 返回 preventContinuation |
| 1357 | `completed` | **正常完成**（无 tool_use + 所有 hook 通过） |
| 1515 | `aborted_tools` | 工具执行期间 abort |
| 1520 | `hook_stopped` | PreToolUse hook 发了 hook_stopped_continuation |
| 1711 | `max_turns` | 超过 `maxTurns`（带 `turnCount`） |

### 4.2 继续理由 `Continue`（7 个 continue 站点，写进 `state.transition`）

| 行号 | reason | 含义 |
|---|---|---|
| 1110 | `collapse_drain_retry` | 排空 staged collapse 后重试（带 `committed` 计数）|
| 1162 | `reactive_compact_retry` | 反应式压缩后重试 |
| 1217 | `max_output_tokens_escalate` | 8k → 64k 重试同一请求 |
| 1246 | `max_output_tokens_recovery` | 注入续写消息（带 `attempt`）|
| 1302 | `stop_hook_blocking` | Stop hook 阻断，把错误喂回模型 |
| 1338 | `token_budget_continuation` | +500k 预算续跑 |
| 1725 | `next_turn` | **正常的下一轮**（有工具结果）|

`transition` 字段的注释直接说了它的存在意义（`src/query.ts:214-215`）：
```
// Why the previous iteration continued. Undefined on first iteration.
// Lets tests assert recovery paths fired without inspecting message contents.
```
**它是给测试用的可观测性钩子**，同时被 collapse drain 的守卫（1092）实际读取。

### 4.3 ⚠️ 还原缺失：`Terminal` / `Continue` 的类型定义丢了

`src/query.ts:104` 有 `import type { Terminal, Continue } from './query/transitions.js'`，但 `src/query/transitions.ts` 全文只有 3 行：

```ts
// src/query/transitions.ts:1
export function transitionQueryState<T>(value: T): T {
  return value
}
```

**这两个类型在还原树里不存在**（`grep -rn "type Terminal\|type Continue" src/` 只命中 `ink/terminal.ts` 和 `tokenBudget.ts` 的 `ContinueDecision`）。所以上面的 union 成员是我从 12 个 `return { reason: ... }` 和 7 个 `transition: { reason: ... }` 反推出来的。这是 sourcemap 还原的一个 gap，值得记一笔。

---

## 5. 流式 vs 阻塞：**全流式，但有三处「反流式」补丁**

### 5.1 流式是彻底的
- `queryLoop` 是 AsyncGenerator，每条消息立刻 `yield`
- `deps.callModel` 是 AsyncGenerator，SSE 每个 part 都 yield 一个 `stream_event`（`src/services/api/claude.ts:2300`）
- 每个 `content_block_stop` 立刻 yield 一个 AssistantMessage（`src/services/api/claude.ts:2203`）
- 工具执行是 AsyncGenerator，progress 消息实时 yield（`src/services/tools/toolExecution.ts:492-570` 的 `streamedCheckPermissionsAndCallTool` 用一个 `Stream` 对象把 progress 和最终结果合流）
- 调用方直接 `for await` 消费（REPL.tsx:2825 / QueryEngine.ts:675）

### 5.2 三处「withhold」——故意不流式
1. **prompt-too-long**（`src/query.ts:800-813`）
2. **media-size error**（814-819）
3. **max_output_tokens**（820-822，`isWithheldMaxOutputTokens` @ 175）

这三类错误消息**先扣住不 yield**，等恢复逻辑判定失败才补发。原因见 `src/query.ts:166-174`：SDK 消费者见 `error` 字段就杀会话。

### 5.3 非流式的兜底路径
`queryModelWithoutStreaming`（`src/services/api/claude.ts:709`）存在，用于：
- 流式 idle 超时后的 fallback（`src/services/api/claude.ts:2341-2354`：收到 `message_start` 但没有 `content_block_stop` → 触发非流式重试）
- `queryHaiku()`（3241）、`queryWithModel()`（3300）等侧查询

非流式超时（`src/services/api/claude.ts:807-811`）：
```ts
function getNonstreamingFallbackTimeoutMs(): number {
  const override = parseInt(process.env.API_TIMEOUT_MS || '', 10)
  if (override) return override
  return isEnvTruthy(process.env.CLAUDE_CODE_REMOTE) ? 120_000 : 300_000
}
```

---

## 6. 并发工具调用：两套实现

### 6.1 路径 A：`runTools`（批处理，默认）— `src/services/tools/toolOrchestration.ts:19`

**核心是 `partitionToolCalls`（91-116）**：把 tool_use 序列切成「连续的 concurrency-safe 段」和「单个非 safe 工具」：

```ts
// src/services/tools/toolOrchestration.ts:95
return toolUseMessages.reduce((acc: Batch[], toolUse) => {
  const tool = findToolByName(toolUseContext.options.tools, toolUse.name)
  const parsedInput = tool?.inputSchema.safeParse(toolUse.input)
  const isConcurrencySafe = parsedInput?.success
    ? (() => {
        try {
          return Boolean(tool?.isConcurrencySafe(parsedInput.data))
        } catch {
          // If isConcurrencySafe throws (e.g., due to shell-quote parse failure),
          // treat as not concurrency-safe to be conservative
          return false
        }
      })()
    : false
  if (isConcurrencySafe && acc[acc.length - 1]?.isConcurrencySafe) {
    acc[acc.length - 1]!.blocks.push(toolUse)
  } else {
    acc.push({ isConcurrencySafe, blocks: [toolUse] })
  }
  return acc
}, [])
```

**关键：分段保序**。`[Read, Read, Edit, Read]` → `[[Read,Read] 并发]`, `[[Edit] 串行]`, `[[Read] 并发]`。批次之间严格顺序，批次内部才并发。

- 并发批：`runToolsConcurrently`（152-177）→ `all(generators, getMaxToolUseConcurrency())`
- 串行批：`runToolsSerially`（118-150）

**并发上限**（`src/services/tools/toolOrchestration.ts:8-12`）：
```ts
function getMaxToolUseConcurrency(): number {
  return (
    parseInt(process.env.CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY || '', 10) || 10
  )
}
```
**默认 10**，env `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 可调。

**并发原语 `all()`**（`src/utils/generators.ts:32-72`）：一个手写的、带并发上限的 async generator 归并器。用 `Promise.race(promises)` 轮询，谁先出结果先 yield，一个 generator 完成就从 `waiting` 里补一个进来。**注意它不保证顺序**——并发批内部的结果是**完成顺序**，不是调用顺序。

**contextModifier 的处理**（`src/services/tools/toolOrchestration.ts:31-63`）：并发批里的 context 修改被**攒起来，等整批跑完再按 block 顺序依次 apply**，避免并发写 context 打架。

### 6.2 路径 B：`StreamingToolExecutor`（流式，Statsig 门控）— `src/services/tools/StreamingToolExecutor.ts:40`

门控：`checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_streaming_tool_execution2')`（`src/query/config.ts:33`）。

**这是更激进的版本：模型还在流式输出时，已解析出的 tool_use 立刻开跑。**

工具状态机（`StreamingToolExecutor.ts:19`）：
```ts
type ToolStatus = 'queued' | 'executing' | 'completed' | 'yielded'
```

并发准入（129-135）：
```ts
private canExecuteTool(isConcurrencySafe: boolean): boolean {
  const executingTools = this.tools.filter(t => t.status === 'executing')
  return (
    executingTools.length === 0 ||
    (isConcurrencySafe && executingTools.every(t => t.isConcurrencySafe))
  )
}
```
即：**要么当前没有任何工具在跑，要么新工具和所有在跑的工具都是 concurrency-safe。** 非 safe 工具必须独占。

`processQueue`（140-151）：遇到不能跑的**非 safe** 工具就 `break`（保序）；safe 工具跳过继续找。

**三级 AbortController 树**：
```
toolUseContext.abortController              （查询级，用户 Ctrl+C）
  └─ siblingAbortController                 （executor 级，Bash 错误级联）
       └─ toolAbortController (每个工具一个)  （工具级，权限拒绝）
```
- `siblingAbortController`（59-61）：**只有 Bash 出错才 abort 兄弟**（354-364）：
```ts
// StreamingToolExecutor.ts:356
// Only Bash errors cancel siblings. Bash commands often have implicit
// dependency chains (e.g. mkdir fails → subsequent commands pointless).
// Read/WebFetch/etc are independent — one failure shouldn't nuke the rest.
if (tool.block.name === BASH_TOOL_NAME) {
  this.hasErrored = true
  this.erroredToolDescription = this.getToolDescription(tool)
  this.siblingAbortController.abort('sibling_error')
}
```
- `toolAbortController`（301-318）：权限对话框拒绝时 abort 会**向上冒泡**到查询级 controller（注释引用了 issue #21056 的回归）。

**三种合成错误**（`getAbortReason` @ 210-231 + `createSyntheticErrorMessage` @ 153-205）：
`'sibling_error'` / `'user_interrupted'` / `'streaming_fallback'`。目的都一样：**保证每个 tool_use 都有配对的 tool_result**，否则下一次 API 请求直接 400。

`interruptBehavior()`（233-241）：工具可以声明被打断时是 `'cancel'`（杀掉）还是 `'block'`（不允许打断），默认 `'block'`。

**结果保序**（`getCompletedResults` @ 412-440）：按 `this.tools` 数组顺序（= 到达顺序）扫描，遇到「executing 且非 safe」就 `break`。progress 消息**永远立刻 yield**，不受顺序约束。

### 6.3 哪些工具是 concurrency-safe？

默认 **false**（`src/Tool.ts:759`，`TOOL_DEFAULTS.isConcurrencySafe = () => false`，注释「assume not safe」）。

显式声明 `true` 的（29 个文件命中，主要是只读/查询类）：
`GrepTool` `GlobTool` `FileReadTool` `WebFetchTool` `WebSearchTool` `LSPTool` `ToolSearchTool` `Task*Tool`(Create/Get/List/Stop/Update/Output) `ConfigTool` `BriefTool` `ListMcpResourcesTool` `ReadMcpResourceTool` `RemoteTriggerTool` `SyntheticOutputTool` `EnterPlanModeTool` `ExitPlanModeV2Tool` `AskUserQuestionTool` `CronListTool` `TungstenTool` …

两个特例：
- **BashTool**（`src/tools/BashTool/BashTool.tsx:434`）：**输入相关**
```ts
isConcurrencySafe(input) {
  return this.isReadOnly?.(input) ?? false;
},
isReadOnly(input) {
  const compoundCommandHasCd = commandHasAnyCd(input.command);
  const result = checkReadOnlyConstraints(input, compoundCommandHasCd);
  return result.behavior === 'allow';
},
```
即：**只读的 bash 命令可以并发，写操作串行。**
- **AgentTool**（`src/tools/AgentTool/AgentTool.tsx:1273`）：**恒为 true** —— 所以多个子代理天然并行跑。

`FileEditTool` / `FileWriteTool` **完全没有 `isConcurrencySafe`** → 走默认 false → 永远串行。

---

## 7. 单个工具的执行链条（`runToolUse`）

`src/services/tools/toolExecution.ts:337`，签名：
```ts
export async function* runToolUse(
  toolUse: ToolUseBlock,
  assistantMessage: AssistantMessage,
  canUseTool: CanUseToolFn,
  toolUseContext: ToolUseContext,
): AsyncGenerator<MessageUpdateLazy, void>
```

顺序（每一步失败都产出 `is_error: true` 的 tool_result，**绝不抛到循环里**）：

1. **查表**（345-356）：`findToolByName`；找不到再查 `getAllBaseTools()` 的 **alias**（老 transcript 里的废弃工具名，如 `KillShell` → `TaskStop`）
2. **工具不存在** → `<tool_use_error>Error: No such tool available: {name}</tool_use_error>`（396-410）
3. **abort 检查**（415-453）→ `CANCEL_MESSAGE`
4. → `streamedCheckPermissionsAndCallTool`（492）→ `checkPermissionsAndCallTool`（599）：
   - **a. Zod 校验**（615-680）：`tool.inputSchema.safeParse(input)`。注释：「surprisingly, the model is not great at generating valid input」。失败时还会加 `buildSchemaNotSentHint()`（578）—— 如果这是个 deferred tool 且不在已发现集合里，提示模型先 `ToolSearch` 加载它。
   - **b. 语义校验**（683-733）：`tool.validateInput?.(parsedInput.data, toolUseContext)`
   - **c. Bash 分类器预热**（740-752）：`startSpeculativeClassifierCheck()`，**投机性并行**，跟 hook 和权限对话框同时跑
   - **d. 防御性剥离**（756-773）：从 Bash input 里删掉 `_simulatedSedEdit`（只能由权限系统注入）
   - **e. backfill 克隆**（775-793）：hook/permission 看到 backfill 过的 input，`call()` 看到原始 input（保 transcript/VCR hash 稳定）
   - **f. PreToolUse hooks**（800-891）：可以返回 `hookPermissionResult`（直接裁决）/ `hookUpdatedInput`（改输入）/ `preventContinuation` / `stop`
   - **g. 权限裁决**（918-1104）：`resolveHookPermissionDecision(...)` → 内部走 `canUseTool`。`behavior !== 'allow'` → 产出 error tool_result 并 return
   - **h. `tool.call()`**（1207-1222）：
```ts
const result = await tool.call(
  callInput,
  { ...toolUseContext, toolUseId: toolUseID,
    userModified: permissionDecision.userModified ?? false },
  canUseTool,
  assistantMessage,
  progress => { onToolProgress({ toolUseID: progress.toolUseID, data: progress.data }) },
)
```
   - **i. PostToolUse hooks + 结果映射**（1397+）：`tool.mapToolResultToToolResultBlockParam()` → `processToolResultBlock()`（按 `maxResultSizeChars` 截断）

**鉴权的完整位置**：在 Zod 校验**之后**、`tool.call()` **之前**。顺序是 **校验 → hook → 鉴权 → 执行**，不是「鉴权 → 校验」。

---

## 8. 这个项目「没做」/「做得很轻」的

1. **没有显式状态机**。没有 FSM 库、没有 `switch (state)`、没有状态转移表。所谓状态机是 12 个 `return` + 7 个 `continue` 的隐式编码。`src/query/transitions.ts` 名字像状态机模块，实际只有一个 identity 函数 `transitionQueryState<T>(value: T): T { return value }` —— 这是个**给未来 step() 提取预留的占位符**（`src/query/config.ts:10-12` 的注释明说「makes future step() extraction tractable — a pure reducer can take (state, event, config)」）。**他们想重构成 reducer，还没做。**

2. **没有 planner / reflection / self-critique 层**。循环体里没有任何「先规划再执行」的结构。规划完全靠 prompt（`EnterPlanMode` / `ExitPlanMode` 只是改权限模式的工具）。

3. **没有工具调用的重试**。工具失败就是失败，产出 error tool_result 喂回模型，让模型自己决定重试。唯一的重试是 **API 层**（`withRetry` / fallback model）和**恢复通道**（compact / max_tokens）。

4. **DI 只做了 4 个点**。`runTools`、`handleStopHooks`、`logEvent`、queue ops 都还是硬 import（`src/query/deps.ts:19-20` 的 TODO 明写）。

5. **并发批内不保序**。`all()`（`src/utils/generators.ts:32`）用 `Promise.race`，yield 顺序 = 完成顺序。只有批与批之间、以及 StreamingToolExecutor 的 `getCompletedResults()` 才做顺序保证。

6. **`Terminal` / `Continue` 类型在还原树里丢失**（见 §4.3）。

---

## 9. 出乎意料 / 值得学的设计

1. **「withhold 可恢复错误」**（`src/query.ts:788-825`）：错误消息先扣住不流式吐出，等恢复逻辑判定完再决定暴露与否。这是「流式 API + 内部重试」的经典矛盾，他们的解法很干净。

2. **一个 content_block = 一个 AssistantMessage**（`src/services/api/claude.ts:2171-2205`）。不是「一个 API 响应 = 一个消息」。这让 UI 能逐块渲染，也让 `toolUseBlocks` 的收集变成简单的 flatMap。

3. **Bash 错误才级联杀兄弟**（`StreamingToolExecutor.ts:356-364`）。Read/WebFetch 失败不影响并行的其他工具 —— 一个基于「工具语义」的、而非「一刀切」的容错策略。

4. **prefetch 的「零等待消费」**（`src/query.ts:1599-1614`）：memory prefetch 只在 `settledAt !== null` 时消费，没好就下一轮再看。「the prefetch gets as many chances as there are loop iterations before the turn ends」。

5. **Haiku 侧查询藏在主模型的流式延迟下**（`src/query.ts:1469` + 注释 1054）：tool use summary 用 Haiku（~1s）生成，Promise 传给下一轮，在下一轮模型流式（5-30s）之后才 await —— **免费的延迟**。

6. **backfill 的双份输入**（`src/query.ts:742-787` + `toolExecution.ts:775-793`）：yield 出去的消息带 backfill 字段（给 UI/SDK/hook），回流给 API 的消息保持原样（保 prompt cache 字节一致）。这个「同一条消息两个视图」的技巧非常实用。

7. **注释里全是事故报告**。`src/query.ts:1292-1296`（无限循环烧了几千次 API 调用）、`autoCompact.ts:64-66`（1,279 个 session 连续失败 50+ 次，每天浪费 25 万次 API 调用）、`StreamingToolExecutor.ts:296-300`（引用 issue #21056）。这些注释比任何文档都有价值。

8. **`using` 声明**（`src/query.ts:301`）：用 TC39 explicit resource management 保证 prefetch 在 generator 任何退出路径（return / throw / .return()）都被 dispose。

---

## 10. 关键常量速查表

| 常量 | 值 | 位置 |
|---|---|---|
| `MAX_OUTPUT_TOKENS_RECOVERY_LIMIT` | `3` | `src/query.ts:164` |
| `ESCALATED_MAX_TOKENS` | `64_000` | `src/utils/context.ts:25` |
| 工具并发上限 | `10`（env `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`） | `src/services/tools/toolOrchestration.ts:8-12` |
| `COMPLETION_THRESHOLD`（token budget） | `0.9` | `src/query/tokenBudget.ts:3` |
| `DIMINISHING_THRESHOLD` | `500` | `src/query/tokenBudget.ts:4` |
| 收益递减判定：连续续跑次数 | `>= 3` | `src/query/tokenBudget.ts:60` |
| `AUTOCOMPACT_BUFFER_TOKENS` | `13_000` | `src/services/compact/autoCompact.ts:62` |
| `WARNING_THRESHOLD_BUFFER_TOKENS` | `20_000` | `src/services/compact/autoCompact.ts:63` |
| `ERROR_THRESHOLD_BUFFER_TOKENS` | `20_000` | `src/services/compact/autoCompact.ts:64` |
| `MANUAL_COMPACT_BUFFER_TOKENS` | `3_000` | `src/services/compact/autoCompact.ts:65` |
| `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` | `3` | `src/services/compact/autoCompact.ts:68` |
| 非流式 fallback 超时 | `300_000`ms（remote: `120_000`） | `src/services/api/claude.ts:807-811` |
| `turnCount` 初值 | `1` | `src/query.ts:276` |
| Statsig 门控（流式工具执行） | `tengu_streaming_tool_execution2` | `src/query/config.ts:33` |
| GrowthBook 门控（otk escalate） | `tengu_otk_slot_v1`（默认 `false`） | `src/query.ts:1195` |

---

## 11. 给写 HTML 的人：一张图的骨架

```
┌─ query() ──────────────────────────────────────────────────────┐
│  yield* queryLoop()                        [query.ts:230]      │
│  └─ while (true)                           [query.ts:307]      │
│      1  stream_request_start               [337]               │
│      2  queryTracking.depth++              [347]               │
│      3  applyToolResultBudget              [379]               │
│      4  snip → microcompact → collapse → autocompact [396-543] │
│      5  blocking limit?  ─────────────────► RETURN blocking_limit
│      6  deps.callModel()  ← 流式 SSE       [659]               │
│         ├ stream_event ×N            (yield)                   │
│         ├ AssistantMessage ×N        (yield, 每个 content block)│
│         ├ withhold 413/media/otk     [788-825]                 │
│         ├ toolUseBlocks.push → needsFollowUp = true [832-834]  │
│         └ StreamingToolExecutor.addTool()  ← 边流边跑 [841-843]│
│         catch FallbackTriggeredError → 换模型 continue [894]   │
│      7  aborted? ─────────────────────────► RETURN aborted_streaming
│      8  !needsFollowUp?                    [1062]              │
│         ├ 413 → collapse drain ──► CONTINUE collapse_drain_retry
│         ├ 413 → reactive compact ► CONTINUE reactive_compact_retry
│         ├ otk → escalate 64k ────► CONTINUE max_output_tokens_escalate
│         ├ otk → 续写 (≤3次) ─────► CONTINUE max_output_tokens_recovery
│         ├ stop hooks blocking ───► CONTINUE stop_hook_blocking
│         ├ token budget < 90% ────► CONTINUE token_budget_continuation
│         └ 否则 ───────────────────► RETURN completed
│      9  runTools / StreamingToolExecutor   [1380]              │
│         ├ partitionToolCalls: [safe,safe][unsafe][safe]        │
│         ├ 并发批: all(gens, cap=10)                            │
│         └ 串行批: 逐个 runToolUse                              │
│     10  Haiku tool-use summary (不 await)  [1469]              │
│     11  aborted? ─────────────────────────► RETURN aborted_tools
│     12  hook_stopped? ────────────────────► RETURN hook_stopped
│     13  attachments + memory/skill prefetch 消费 [1580-1628]   │
│     14  refreshTools() (新 MCP 工具)       [1660]              │
│     15  maxTurns? ────────────────────────► RETURN max_turns
│     16  state = { messages: [...窗口, ...assistant, ...results] }
│         ──────────────────────────────────► CONTINUE next_turn
└────────────────────────────────────────────────────────────────┘
```

单工具执行链（`toolExecution.ts:337 → 599`）：
```
findToolByName (+alias 回退)
  → abort 检查
  → Zod safeParse            [615]  ❌ InputValidationError
  → tool.validateInput()     [683]  ❌ <tool_use_error>
  → 投机性 Bash 分类器预热    [740]
  → 剥离 _simulatedSedEdit   [756]
  → backfillObservableInput  [775]  （双视图：hook 看 backfill，call() 看原始）
  → PreToolUse hooks         [800]  ❌ stop / preventContinuation
  → canUseTool 鉴权          [921]  ❌ 权限拒绝
  → tool.call()              [1207] ✅
  → PostToolUse hooks + mapToolResultToToolResultBlockParam [1397]
```
