# 07 · 终止与人类介入（Termination & Human Handoff）—— Claude Code 源码笔记

> 目标仓库：`claudecode-src/`。本文所有行号基于当前 checkout。
> 核心文件：`src/query.ts`（主循环，1730 行）、`src/query/tokenBudget.ts`、`src/query/stopHooks.ts`、`src/QueryEngine.ts`、`src/hooks/useCanUseTool.tsx`、`src/hooks/toolPermission/handlers/interactiveHandler.ts`、`src/hooks/toolPermission/PermissionContext.ts`、`src/services/tools/toolExecution.ts`、`src/tools/AskUserQuestionTool/`、`src/tools/ExitPlanModeTool/`。

---

## 0. 结论速览

- 主循环是 `queryLoop()` 里的一个裸 `while (true)`（`src/query.ts:307`）。它**没有**任何"最大迭代次数"作为默认硬顶——退出全靠 `return { reason: ... }`。
- **首要终止信号不是 `stop_reason`，而是"这一轮流式返回里有没有出现 `tool_use` block"**。代码里有一个布尔量 `needsFollowUp`，只要模型这轮吐了工具调用就置 `true`；流结束后若为 `false`，循环就收尾（`src/query.ts:558`、`832-835`、`1062`）。源码明确注释 `stop_reason === 'tool_use'` **不可靠**（`src/query.ts:553-556`）。
- 一共 **12 个 `return { reason: ... }`** 退出点，reason 枚举为：`completed / blocking_limit / image_error / model_error / aborted_streaming / prompt_too_long / stop_hook_prevented / aborted_tools / hook_stopped / max_turns`。
- 预算相关的"结束"有**四套彼此独立的机制**：`maxTurns`（仅 `-p`/SDK，无默认值）、`TOKEN_BUDGET` +500k 自动续跑、API `task_budget`（beta，服务端倒计时）、`maxBudgetUsd`（美元预算，在 QueryEngine 层）。
- 审批（approval）是一个**三态决策** `allow | deny | ask`。`ask` 触发交互式弹窗 `handleInteractivePermission`，它把本地对话框、远程 bridge、channel（Telegram 等）、PermissionRequest hook、bash 分类器**放在一起竞速**，谁先 resolve 谁赢。
- 用户拒绝 = `cancelAndAbort()`，返回一个 `behavior:'ask'` 的决策 + 一段固定文案 `REJECT_MESSAGE`，最终变成一个 `is_error:true` 的 `tool_result` 喂回模型，告诉它"STOP what you are doing and wait for the user"。
- 澄清提问由 **`AskUserQuestionTool`** 实现（多选题，1-4 题，每题 2-4 个选项），它靠 `checkPermissions` 永远返回 `ask` 借用整套权限弹窗基础设施来采集答案。

---

## 1. 主循环的结构与"结束"的本质

对外导出的是 `query()`（`src/query.ts:219`），它只是包了一层 `queryLoop()`（`src/query.ts:241`）来处理命令生命周期通知。真正的循环体在：

```ts
// src/query.ts:306-307
// eslint-disable-next-line no-constant-condition
while (true) {
```

循环内不存在"计数到 N 就退出"的守卫。它的唯一出口是散落在各处的 12 个 `return { reason }`。跨迭代的可变状态封装在 `State` 里（`src/query.ts:204-217`），每次要"继续下一轮"时不是 `continue` 一个自增计数器，而是构造一个新的 `State` 对象赋给 `state` 再 `continue`（比如 `src/query.ts:1715-1727` 的 `next` / `transition: { reason: 'next_turn' }`）。`turnCount` 从 1 起（`src/query.ts:276`），每次进入下一轮 `nextTurnCount = turnCount + 1`（`src/query.ts:1679`）。

`query()` 的返回类型签名是 `AsyncGenerator<..., Terminal>`（`src/query.ts:227`），即 generator 的"return value"就是那个 `{ reason }` 对象。

> **还原缺口（如实记录）**：`query.ts:104` 从 `./query/transitions.js` 导入了 `Terminal` 与 `Continue` 两个类型，但还原出来的 `src/query/transitions.ts` **只有 3 行**，仅剩一个 `transitionQueryState()` 桩函数，`Terminal`/`Continue` 的联合类型定义在还原过程中丢失了。所以要枚举全部终止/续跑理由，只能从 `query.ts` 里的字面量 `return { reason: ... }` 反推——本文第 2 节即为此表。

---

## 2. 终止条件全表（12 个 return 点）

| # | 行号 | `reason` | 触发条件 | 含义 |
|---|---|---|---|---|
| 1 | `query.ts:646` | `blocking_limit` | 自动压缩关闭时，token 估算达到硬阻断线 | 预留空间给手动 `/compact` |
| 2 | `query.ts:977` | `image_error` | 抛出 `ImageSizeError`/`ImageResizeError` | 图像太大 |
| 3 | `query.ts:996` | `model_error` | `deps.callModel` 抛异常（本不该发生） | 运行时/模型故障 |
| 4 | `query.ts:1051` | `aborted_streaming` | 流式过程中 abort 信号被触发 | Ctrl+C / 中断 |
| 5 | `query.ts:1175` | `image_error`/`prompt_too_long` | 被扣留的 413 / 媒体错误恢复失败 | reactive compact 也救不回来 |
| 6 | `query.ts:1182` | `prompt_too_long` | context-collapse 扣留但无法恢复 | 同上 |
| 7 | `query.ts:1264` | `completed` | 最后一条消息是 API 错误（限流/鉴权等） | 不跑 stop hook，直接完成 |
| 8 | `query.ts:1279` | `stop_hook_prevented` | Stop hook 返回 `continue:false` | 用户 hook 主动阻止收尾 |
| 9 | `query.ts:1357` | `completed` | **正常结束**：`!needsFollowUp` 且各恢复路径都不触发 | 模型不再要工具 → 收工 |
| 10 | `query.ts:1515` | `aborted_tools` | 工具执行阶段被 abort | Ctrl+C 中断工具 |
| 11 | `query.ts:1520` | `hook_stopped` | 工具产出 `hook_stopped_continuation` 附件 | PostToolUse/PreToolUse hook 叫停 |
| 12 | `query.ts:1711` | `max_turns` | `maxTurns && nextTurnCount > maxTurns` | 达到轮次上限 |

其中 **#9（`completed`）是绝大多数交互式会话的正常终点**。

---

## 3. "模型不再发起工具调用" —— 主终止信号 `needsFollowUp`

在每次迭代开始，声明：

```ts
// src/query.ts:551-558
const assistantMessages: AssistantMessage[] = []
const toolResults: (UserMessage | AttachmentMessage)[] = []
// @see https://docs.claude.com/en/docs/build-with-claude/tool-use
// Note: stop_reason === 'tool_use' is unreliable -- it's not always set correctly.
// Set during streaming whenever a tool_use block arrives — the sole
// loop-exit signal. If false after streaming, we're done (modulo stop-hook retry).
const toolUseBlocks: ToolUseBlock[] = []
let needsFollowUp = false
```

流式消费模型输出时，只要某条 assistant 消息里含 `tool_use` block，就把它们收集起来并置 `needsFollowUp = true`：

```ts
// src/query.ts:826-835
if (message.type === 'assistant') {
  assistantMessages.push(message)
  const msgToolUseBlocks = message.message.content.filter(
    content => content.type === 'tool_use',
  ) as ToolUseBlock[]
  if (msgToolUseBlocks.length > 0) {
    toolUseBlocks.push(...msgToolUseBlocks)
    needsFollowUp = true
  }
```

流结束后，如果 `!needsFollowUp`，就走"收尾分支"（`src/query.ts:1062`）：里面依次处理"被扣留的可恢复错误 → max_output_tokens 恢复 → Stop hook → TOKEN_BUDGET 判定"，全部不拦截时最终 `return { reason: 'completed' }`（`src/query.ts:1357`）。

反之若 `needsFollowUp` 为真，则执行工具（`src/query.ts:1380-1382` 的 `runTools(...)`），把 tool_result 拼进新 `State`，`continue` 到下一轮。**这就是 agent 循环"继续 or 停止"的分岔点——完全由模型是否要工具决定，而不是任何显式的"结束"信号。**

模型没有"我做完了"的显式 token/工具。要主动交还控制权，模型的手段是：**不再发起任何 tool_use，只回文字**（→ `completed`），或者调用会阻塞等待人的工具（`AskUserQuestion` / `ExitPlanMode`，见第 8 节）。

---

## 4. `stop_reason` 的角色（被判定为不可靠，仅供 SDK 结果上报）

主循环本身**不读** `stop_reason` 来决定去留（注释 `query.ts:554` 明说不可靠）。`stop_reason` 只在 `QueryEngine` 层被捕获，用于最终 SDK `result` 消息的字段和成功判定：

```ts
// src/QueryEngine.ts:663-664, 765-766, 806-807
let lastStopReason: string | null = null
...
if (message.message.stop_reason != null) { lastStopReason = message.message.stop_reason }
...
if (message.event.delta.stop_reason != null) { lastStopReason = message.event.delta.stop_reason }
```

成功判定 `isResultSuccessful()`（`src/utils/queryHelpers.ts:56-94`）里，`stop_reason` 只作为兜底：当最后一条消息既不是"以 text/thinking 结尾的 assistant"、也不是"全是 tool_result 的 user"时，只要 `stopReason === 'end_turn'` 仍算成功（`queryHelpers.ts:93`）——这是为了兼容"模型看完子代理结果后决定啥也不说、`end_turn` + 0 内容块"的情形（注释 `queryHelpers.ts:83-92`）。

---

## 5. 预算耗尽如何处理（四套机制 + 若干恢复循环）

### 5.1 `maxTurns`（轮次上限）—— 唯一"硬性早停"，但无默认值

CLI 选项 `--max-turns <turns>`，帮助文本写明 **"only works with --print"**（`src/main.tsx:982` 附近的 commander 定义）。它没有默认值，交互式 REPL 根本不设它。判定在循环尾部：

```ts
// src/query.ts:1704-1712
if (maxTurns && nextTurnCount > maxTurns) {
  yield createAttachmentMessage({
    type: 'max_turns_reached',
    maxTurns,
    turnCount: nextTurnCount,
  })
  return { reason: 'max_turns', turnCount: nextTurnCount }
}
```

被 abort 时也会顺带补一条 `max_turns_reached`（`src/query.ts:1506-1514`）。`print.ts` 收到该附件后把 SDK 结果标成 `subtype: 'error_max_turns'` / `is_error: true`（`src/cli/print.ts:842-870`）。

### 5.2 `TOKEN_BUDGET`（+500k 自动续跑）—— `feature('TOKEN_BUDGET')` 门控

这是"用户在 prompt 里写 `+500k` / `use 2M tokens`"触发的自动续跑机制。解析器在 `src/utils/tokenBudget.ts`：`parseTokenBudget()` 识别 `+500k` / `use/spend 2M tokens`，乘数 `k=1e3, m=1e6, b=1e9`（`utils/tokenBudget.ts:11-15`）。

决策逻辑在 `src/query/tokenBudget.ts::checkTokenBudget()`。两个常量：

```ts
// src/query/tokenBudget.ts:3-4
const COMPLETION_THRESHOLD = 0.9
const DIMINISHING_THRESHOLD = 500
```

- 子代理（`agentId` 存在）或预算 ≤ 0 → 直接 `stop`（`tokenBudget.ts:51-53`）。
- 若"未进入收益递减"且 `turnTokens < budget * 0.9` → `continue`：`continuationCount++`，返回一条 nudge 文案让模型"接着干、别总结"（`tokenBudget.ts:64-76`）。
- **收益递减检测**：`continuationCount >= 3` 且最近两次增量都 `< 500` token → `isDiminishing`，提前停（`tokenBudget.ts:59-62`、`78-90`）。

nudge 文案：

```ts
// src/utils/tokenBudget.ts:66-73
export function getBudgetContinuationMessage(pct, turnTokens, budget): string {
  const fmt = (n) => new Intl.NumberFormat('en-US').format(n)
  return `Stopped at ${pct}% of token target (${fmt(turnTokens)} / ${fmt(budget)}). Keep working — do not summarize.`
}
```

在主循环里，它接在"正常收尾"之后、`return completed` 之前（`src/query.ts:1308-1355`）：`decision.action === 'continue'` 就把 nudge 作为一条 `isMeta:true` 的 user 消息塞进新 `State`，`transition: { reason: 'token_budget_continuation' }`，`continue`（`src/query.ts:1316-1340`）。否则记 `tengu_token_budget_completed` 事件后落到 `return { reason: 'completed' }`。

### 5.3 API `task_budget`（beta `task-budgets-2026-03-13`）—— 服务端倒计时

与 5.2 完全不同：这是把预算 `total` 通过 `output_config.task_budget` 传给 API，由**服务端**在整个 agentic turn 里倒计时（`QueryParams.taskBudget: { total }`，`src/query.ts:193-197`）。客户端只需在**压缩边界**上帮服务端补算"被摘要掉的那段窗口"，用一个 loop-local 的 `taskBudgetRemaining` 累减（`src/query.ts:291`、`508-515`、`1138-1146`）。注释解释得很细：未压缩时服务端能看到全量历史自己算；压缩后服务端只看到摘要会少算，所以 `remaining` 告诉它 pre-compact 的最终窗口（`src/query.ts:282-291`）。它在每轮调 API 时随 `options.taskBudget` 下发（`src/query.ts:699-706`）。

### 5.4 `maxBudgetUsd`（美元预算）—— 在 QueryEngine 层，不在主循环

CLI `--max-budget-usd`。判定在 `QueryEngine.submitMessage` 的消息消费循环里，每条消息后检查：

```ts
// src/QueryEngine.ts:972-1002
if (maxBudgetUsd !== undefined && getTotalCost() >= maxBudgetUsd) {
  ...
  yield {
    type: 'result',
    subtype: 'error_max_budget_usd',
    is_error: true,
    ...
    errors: [`Reached maximum budget ($${maxBudgetUsd})`],
  }
  return
}
```

它直接 `return` 掉整个 `submitMessage` generator——注意这是**外层**停机，而不是给主循环发信号。

### 5.5 上下文/输出相关的"耗尽"与恢复循环

- **`blocking_limit`**（`src/query.ts:628-648`）：仅当自动压缩关闭时才检查。`calculateTokenWarningState()` 若报 `isAtBlockingLimit`，yield 一条 `PROMPT_TOO_LONG_ERROR_MESSAGE` 后 `return { reason: 'blocking_limit' }`。目的是给用户留手动 `/compact` 的空间。
- **`prompt_too_long` 恢复链**（`src/query.ts:1062-1183`）：413 错误先被"扣留"（withheld），收尾时依次尝试 context-collapse drain → reactive compact；都救不回来才 yield 错误并 `return { reason: 'prompt_too_long' }`。注释特别强调：**不能 fall through 到 stop hook**，否则会 error→hook 阻塞→重试→error 的死循环（`src/query.ts:1168-1172`）。
- **`max_output_tokens` 恢复**（`src/query.ts:1185-1256`）：常量 `MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3`（`src/query.ts:164`）。先尝试把 8k 默认上限升到 `ESCALATED_MAX_TOKENS`（64k，`transition: 'max_output_tokens_escalate'`）重试一次；仍不够就走多轮恢复，每次注入一条"Output token limit hit. Resume directly..."的 `isMeta` 消息（`src/query.ts:1224-1229`），最多 3 次，超了才把错误 surface 出来。

---

## 6. 审批（Approval）流程

### 6.1 三态决策：`allow | deny | ask`

每个工具通过 `checkPermissions(input, context)` 返回一个 `PermissionDecision`，三种 behavior：
- `allow`：直接放行（可带 `updatedInput`）。
- `deny`：硬拒绝（配置规则命中 deny，或 hook/分类器判定）。
- `ask`：需要人来定夺 → 触发交互式弹窗。

`ToolDef` 的默认 `checkPermissions` 是 allow（见 recon 笔记 `Tool.ts:758`），大部分工具只覆盖需要询问的分支。规则层由 `hasPermissionsToUseTool()`（`src/utils/permissions/permissions.ts`）根据 allow/deny/ask 规则表算出 behavior。

### 6.2 入口：`useCanUseTool`（`src/hooks/useCanUseTool.tsx`）

`CanUseToolFn` 签名（`useCanUseTool.tsx:27`）：

```ts
export type CanUseToolFn<Input> = (
  tool, input, toolUseContext, assistantMessage, toolUseID,
  forceDecision?: PermissionDecision<Input>
) => Promise<PermissionDecision<Input>>
```

流程（`useCanUseTool.tsx:32-160`）：
1. 若已 abort → 立即 resolve 成取消（`resolveIfAborted`）。
2. `forceDecision` 优先；否则 `hasPermissionsToUseTool(...)` 拿规则层结果。
3. `allow` → 记账、`buildAllow`、resolve。
4. `deny` → 记 reject 日志；若是 auto-mode 分类器拒绝还会记 `recordAutoModeDenial` 并弹通知；resolve `result`。
5. `ask` → 依次尝试 coordinator handler、swarm-worker handler、bash 投机分类器；都不接管就调 `handleInteractivePermission(...)`（`useCanUseTool.tsx:~160`）。

### 6.3 交互式 handler：多路竞速（`interactiveHandler.ts`）

`handleInteractivePermission()`（`interactiveHandler.ts:57`）**不返回 Promise**，而是往权限确认队列 push 一个 `ToolUseConfirm`，挂上一堆回调（`onAbort/onAllow/onReject/recheckPermission/onUserInteraction/onDismissCheckmark`，`interactiveHandler.ts:92-232`），然后把多个"决策来源"放在一起竞速，用 `createResolveOnce` 的 `claim()` 做原子"谁先谁赢"（`PermissionContext.ts:75-94`）：

- **本地 TUI 对话框**：用户按键 allow/reject。
- **Bridge（CCR / claude.ai）**：`bridgeCallbacks.sendRequest` + `onResponse`，远程手机/网页审批（`interactiveHandler.ts:244-298`）。
- **Channel（Telegram/iMessage/Discord）**：通过 MCP `send_message` 把审批请求推到聊天工具，回复 "yes abc123" 被拦截（`interactiveHandler.ts:300-408`）。
- **PermissionRequest hook**：用户配置的 hook 异步返回决策（`interactiveHandler.ts:410-431`，实现见 `PermissionContext.ts:runHooks` 216-263）。
- **Bash 分类器**：`executeAsyncClassifierCheck` 后台跑 LLM 安全分类器，命中 allow 规则就自动放行并显示 ✓（`interactiveHandler.ts:433-530`）。放行后还有个 1-3 秒的 ✓ 展示窗（终端聚焦 3s，否则 1s，`interactiveHandler.ts:509`）。

有个 200ms 的宽限期防误触取消分类器（`interactiveHandler.ts:115-118`）。

### 6.4 什么操作会触发"询问"

两类：
1. **规则驱动**：命令/文件路径命中 ask 规则（如未列入 allowlist 的 `Bash(...)`、写文件、危险模式）。由 `permissions.ts` 的 ask 规则表决定，返回 `behavior:'ask'`。
2. **工具自身强制 ask**（不看规则）：
   - `AskUserQuestionTool` —— `checkPermissions` 永远 `ask`（`AskUserQuestionTool.tsx` 的 `checkPermissions` 返回 `{ behavior:'ask', message:'Answer questions?' }`）。
   - `ExitPlanModeV2Tool` —— 非 teammate 时永远 `ask`（`{ behavior:'ask', message:'Exit plan mode?' }`，`ExitPlanModeV2Tool.ts:234-238`）。

权限模式（`PermissionMode.ts`）会整体改变 ask 的行为：`bypassPermissions`（即 `--dangerously-skip-permissions`）全放行；`acceptEdits` 自动接受编辑；`plan` 计划模式限制写操作。

### 6.5 非交互模式（`-p`/SDK）怎么处理 `ask`

关键发现（`src/cli/print.ts:4276-4293`）：如果**没有**配 `--permission-prompt-tool`，print 模式的 `canUseTool` 直接返回 `hasPermissionsToUseTool(...)` 的原始结果：

```ts
// src/cli/print.ts:4277-4292
if (!permissionPromptToolName) {
  return async (tool, input, toolUseContext, assistantMessage, toolUseId, forceDecision) =>
    forceDecision ??
    (await hasPermissionsToUseTool(tool, input, toolUseContext, assistantMessage, toolUseId))
}
```

也就是说，`ask` 会原样返回，而在 `toolExecution.ts:995` 里 `behavior !== 'allow'` 一律当作**拒绝**处理（生成 `is_error` 的 tool_result）。**没有人可问 = 视同拒绝。** 若配了 `--permission-prompt-tool <mcpTool>`，则把 `ask` 转发给那个 MCP 工具去裁决（`createCanUseToolWithPermissionPrompt`，`print.ts:4149-4262`），并和 abort 信号竞速（防止无人应答时永久阻塞，`print.ts:4178-4235`）。

---

## 7. 用户拒绝后发生什么

拒绝的产生点是 `PermissionContext.cancelAndAbort()`（`src/hooks/toolPermission/PermissionContext.ts:154-173`）：

```ts
// src/hooks/toolPermission/PermissionContext.ts:154-173
cancelAndAbort(feedback?, isAbort?, contentBlocks?): PermissionDecision {
  const sub = !!toolUseContext.agentId
  const baseMessage = feedback
    ? `${sub ? SUBAGENT_REJECT_MESSAGE_WITH_REASON_PREFIX : REJECT_MESSAGE_WITH_REASON_PREFIX}${feedback}`
    : sub ? SUBAGENT_REJECT_MESSAGE : REJECT_MESSAGE
  const message = sub ? baseMessage : withMemoryCorrectionHint(baseMessage)
  if (isAbort || (!feedback && !contentBlocks?.length && !sub)) {
    ...
    toolUseContext.abortController.abort()   // ← 主代理无反馈的纯拒绝会 abort 整轮
  }
  return { behavior: 'ask', message, contentBlocks }
}
```

注意两个细节：
1. 返回的 behavior 是 `'ask'`（不是 `'deny'`），但 `message` 带的是拒绝文案；下游只看 `!== 'allow'`。
2. **主代理**（非子代理）在"无反馈、无附加内容"的纯拒绝时，会顺手 `abortController.abort()`——把整轮打断，让循环走 `aborted_tools` 路径，直接把控制权交还给用户。带了反馈（用户输入了理由）则不 abort，只把理由拼进 tool_result 让模型继续。

固定文案（`src/utils/messages.ts:207-240`）：

```ts
// src/utils/messages.ts:212-219
export const REJECT_MESSAGE =
  "The user doesn't want to proceed with this tool use. The tool use was rejected (eg. if it was a file edit, the new_string was NOT written to the file). STOP what you are doing and wait for the user to tell you how to proceed."
export const SUBAGENT_REJECT_MESSAGE =
  'Permission for this tool use was denied. ... Try a different approach or report the limitation to complete your task.'
```

差异很有意思：**主代理**被拒 → "停下来等用户"；**子代理**被拒 → "换个思路或如实报告局限继续完成任务"（因为子代理背后没有实时的人）。此外还有 `DENIAL_WORKAROUND_GUIDANCE`（`messages.ts:226-232`）用于 auto/don't-ask 模式，允许模型用合理替代手段但不许恶意绕过。

这个决策最终在 `toolExecution.ts:995-1071` 变成一条喂回模型的消息：

```ts
// src/services/tools/toolExecution.ts:1030-1071
const messageContent: ContentBlockParam[] = [
  { type: 'tool_result', content: errorMessage, is_error: true, tool_use_id: toolUseID },
]
// 拒绝时用户附带的图片/内容块也会拼上去（ask 分支）
...
resultingMessages.push({
  message: createUserMessage({
    content: messageContent,
    toolUseResult: `Error: ${errorMessage}`,
    ...
  }),
})
```

QueryEngine 层还会把每次非 allow 的决策记进 `permissionDenials` 数组（`src/QueryEngine.ts:244-271`），最终随 SDK `result` 消息以 `permission_denials` 字段上报（`QueryEngine.ts:1095`、`1148` 等 6 处）。

---

## 8. 澄清提问 与 计划审批

### 8.1 澄清提问：`AskUserQuestionTool`

这是"agent 主动问人"的核心机制。输入 schema（`AskUserQuestionTool.tsx:14-67`）：`questions` 数组 **1-4 题**，每题 `question`/`header`（chip，≤12 字符，`ASK_USER_QUESTION_TOOL_CHIP_WIDTH=12`）/`options`（**2-4 个**，label ≤1-5 词 + description + 可选 preview）/`multiSelect`（默认 false）。有唯一性校验：题干不能重复、同题选项 label 不能重复（`UNIQUENESS_REFINE`，`AskUserQuestionTool.tsx:32-54`）。

它复用整套权限弹窗基础设施——`checkPermissions` 永远返回 `ask`：

```ts
// src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx (checkPermissions)
async checkPermissions(input) {
  return { behavior: 'ask' as const, message: 'Answer questions?', updatedInput: input };
},
```

其他关键标志：`isReadOnly()===true`、`isConcurrencySafe()===true`、`requiresUserInteraction()===true`、`shouldDefer:true`（延迟工具）。用户在对话框里选的答案由权限组件写进 `input.answers`（schema 里 `answers` 字段注释就是 "collected by the permission component"），然后 `call()` 原样返回 `{ questions, answers, annotations }`。喂回模型的 tool_result（`mapToolResultToToolResultBlockParam`）：`User has answered your questions: ... You can now continue with the user's answers in mind.`

用户拒绝回答时渲染 `User declined to answer questions`。**当 `--channels` 激活时该工具 `isEnabled()===false`**（`AskUserQuestionTool.tsx:135-145`），因为聊天平台上没人盯着 TUI，多选框会挂死。

何时让模型用它，由 prompt 指导（`src/tools/AskUserQuestionTool/prompt.ts:32-44`）：收集偏好、澄清歧义、实现选择、给方向选项。特别地——**plan 模式下**用它澄清需求，但**禁止**用它问"计划好了吗/要不要继续"，那是 `ExitPlanMode` 的活；且不能在问题里提"the plan"，因为用户在调 `ExitPlanMode` 之前根本看不到计划（`prompt.ts:43`）。

### 8.2 计划审批：`ExitPlanModeV2Tool`

计划模式的"人类把关"出口。非 teammate 时 `checkPermissions` 返回 `ask`（`message:'Exit plan mode?'`，`ExitPlanModeV2Tool.ts:234-238`），`requiresUserInteraction()===true`（`:185-194`）。`validateInput` 会在**不在 plan 模式**时直接拒绝（避免弹无意义的审批框，`:204-218`）。

审批通过后 `call()` 负责把权限模式从 `plan` 切回 `prePlanMode`（默认 `default`），并处理 auto 模式的熔断回退（`:357-403`）。喂回模型的 tool_result 明确说 `User has approved your plan. You can now start coding...` 并回显计划全文（`:481-491`）。

teammate 场景是另一条路：`isTeammate()` 时 `checkPermissions` 直接 `allow`，`call()` 把 `plan_approval_request` 写进 team-lead 的 mailbox 等待队友审批（`:264-312`），tool_result 变成"已提交给 team lead，等待批准，不要继续"。这算是**agent 之间**的 handoff，而非人类 handoff。

---

## 9. Stop / SubagentStop hook —— 用户可配置地"阻止结束"

收尾时（`!needsFollowUp`）会跑 Stop hook（`src/query.ts:1267-1306`，实现在 `src/query/stopHooks.ts::handleStopHooks`）。两种拦截：

1. **`preventContinuation`**：hook 返回 `continue: false`（`src/utils/hooks.ts:518-523`）→ `handleStopHooks` 产出 `hook_stopped_continuation` 附件并返回 `preventContinuation:true`（`stopHooks.ts:269-280`、`325-327`）→ 主循环 `return { reason: 'stop_hook_prevented' }`（`query.ts:1278-1280`）。这其实是"hook 强制让 agent 停下"。
2. **`blockingErrors`**：hook 以非零退出/阻塞错误的形式给出反馈（`stopHooks.ts:257-267`、`330-332`）→ 主循环把这些错误拼进历史，`stopHookActive: true`，`continue` 让模型再想想（`query.ts:1282-1306`）。

`stopHookActive` 是**防死循环的关键守卫**：它随 hook input 的 `stop_hook_active` 字段传给用户 hook（`hooks.ts:3674`、`3683`），告诉 hook"你已经在一个 stop-hook 触发的续跑里了"，好让 hook 自己避免无限阻塞。且注释明确：当 stop-hook 阻塞后重试时**不能重置** `hasAttemptedReactiveCompact`，否则 compact→still too long→error→stop hook 阻塞→compact 的无限循环会烧掉几千次 API 调用（`query.ts:1292-1297`）。

另外，最后一条消息是 API 错误时会**跳过** stop hook（`query.ts:1258-1265`），同样是为了防 error→hook→retry 死循环。teammate 还会在 Stop 之后追跑 `TaskCompleted`/`TeammateIdle` hook（`stopHooks.ts:334-453`）。

---

## 10. 人类介入的另一条路：中断（Ctrl+C / abort）

除了审批，人也能通过**中断**随时夺回控制权。载体是 `toolUseContext.abortController`。主循环在三处检查 abort：
- 流式阶段后（`query.ts:1015-1051`）→ `aborted_streaming`。
- 工具执行后（`query.ts:1485-1516`）→ `aborted_tools`。
- Stop hook 执行中（`stopHooks.ts:283-294`）→ preventContinuation。

abort 时会为已发出但没结果的 tool_use 补齐合成 tool_result（`yieldMissingToolResultBlocks`，`query.ts:123-149`；或 streaming executor 的 `getRemainingResults()`），避免 tool_use/tool_result 不配对导致 API 报错。然后根据 `signal.reason` 决定要不要插一条中断消息：`reason === 'interrupt'`（提交式中断）会**跳过**中断消息（后面排队的用户消息已提供上下文），否则 yield `createUserInterruptionMessage`（`query.ts:1046-1050`、`1501-1505`）。`INTERRUPT_MESSAGE = '[Request interrupted by user]'`（`messages.ts:207`）。REPL 里 `user-cancel` reason + 空输入 + 空队列是"真正的空闲取消"信号（`screens/REPL.tsx:3042`）。`QueryEngine.interrupt()` 就是 `this.abortController.abort()`（`QueryEngine.ts:1158-1159`）。

---

## 11. 这个项目"没做 / 做得很轻"的地方（有价值的负面发现）

1. **没有默认轮次上限**。交互式 REPL 的主循环是纯 `while(true)`，`maxTurns` 只在 `-p`/SDK 且用户显式传 `--max-turns` 时生效，无默认值。也就是说交互式会话理论上可以无限轮，只要模型一直要工具。真正的"刹车"是上下文压缩 + token/美元预算 + 人来中断。
2. **模型没有"任务完成"的显式信号**。收工完全由"这一轮没有 tool_use"隐式推断（`needsFollowUp`）。源码甚至主动不信任 `stop_reason`（`query.ts:554`）。
3. **`Terminal`/`Continue` 类型定义在还原中丢失**。`query/transitions.ts` 只剩一个 3 行的桩，导入的两个类型无处可寻——枚举退出理由只能靠扫 `return { reason }` 字面量。
4. **非交互模式没有真正的"人类介入"**：无 `--permission-prompt-tool` 时，任何 `ask` 一律降级为拒绝（`print.ts:4276-4293` + `toolExecution.ts:995`）。所谓 handoff 在 headless 下是"自动否决"。
5. **审批基础设施被"借用"来做非审批的事**。澄清提问（AskUserQuestion）和计划审批（ExitPlanMode）本质上不是"权限"，却都通过 `checkPermissions→ask` 复用同一套弹窗/竞速/队列机制。这是一个精巧但略反直觉的设计：整个"人类介入"表面上是一套 UI，底下全是权限系统。
6. **拒绝语义对主代理/子代理是分化的**：主代理被拒会 abort 整轮并叫模型停下等人；子代理被拒只被鼓励"换方法或报告局限"，因为它背后没有实时的人（`PermissionContext.ts:159-171` + `messages.ts:216-219`）。

---

## 附. 关键文件与行号索引

- 主循环 / 终止：`src/query.ts:307`(while)、`:558/832`(needsFollowUp)、`:1062`(收尾分支)、`:1264/1357`(completed)、`:1279`(stop_hook_prevented)、`:1515`(aborted_tools)、`:1520`(hook_stopped)、`:1705-1712`(max_turns)、`:646`(blocking_limit)、`:164`(MAX_OUTPUT_TOKENS_RECOVERY_LIMIT=3)、`:1188-1256`(otk 恢复)
- 预算：`src/query/tokenBudget.ts:3-4`(常量)、`:45-93`(checkTokenBudget)；`src/utils/tokenBudget.ts:21-73`(解析+nudge)；`src/query.ts:193-197/282-291/508-515/699-706`(task_budget)；`src/QueryEngine.ts:972-1002`(maxBudgetUsd)
- stop_reason：`src/QueryEngine.ts:663-807`、`src/utils/queryHelpers.ts:56-94`(isResultSuccessful)
- 审批入口：`src/hooks/useCanUseTool.tsx:27`(签名)、`:32-160`(流程)
- 交互式竞速：`src/hooks/toolPermission/handlers/interactiveHandler.ts:57-531`
- 决策上下文/拒绝：`src/hooks/toolPermission/PermissionContext.ts:75-94`(resolveOnce)、`:154-173`(cancelAndAbort)、`:216-263`(runHooks)
- 拒绝→tool_result：`src/services/tools/toolExecution.ts:995-1104`、`:599-733`(input 校验)
- 拒绝文案：`src/utils/messages.ts:207-240`
- Stop hook：`src/query/stopHooks.ts:65-473`、`src/utils/hooks.ts:518-523/3639-3697`
- 澄清提问：`src/tools/AskUserQuestionTool/AskUserQuestionTool.tsx`、`prompt.ts:32-44`
- 计划审批：`src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts:185-238/243-492`
- 非交互权限：`src/cli/print.ts:4149-4334`
- 中断/abort：`src/query.ts:1015-1051/1485-1516`、`src/QueryEngine.ts:1158-1159`、`src/utils/messages.ts:207`
