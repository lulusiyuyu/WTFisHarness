# 06-error-recovery · cc（从 journal 重建）

> 本文件由 workflow 结果重建（该 agent 完成了分析但漏写盘）。

## 核心结论

Claude Code 用"把错误变成一条模型可读消息继续跑，实在不行才优雅终止"的分层策略：API 层指数退避重试(500ms×2^n+25%抖动，最多10次)、工具层全部转 is_error 塞回、主循环用 withhold+计数器做多级恢复，处处防"死亡螺旋"，但没有语义级空转检测——前进保证全靠一堆硬上限"3"。

## 关键文件

- `src/services/api/withRetry.ts:52-98 (重试常量)`
- `src/services/api/withRetry.ts:530-548 (getRetryDelay退避公式)`
- `src/services/api/withRetry.ts:696-787 (shouldRetry可重试判定)`
- `src/services/api/withRetry.ts:318-365 (529前台白名单+连续计数fallback)`
- `src/services/api/errors.ts:425-934 (getAssistantMessageFromError错误措辞总仓库)`
- `src/services/api/errors.ts:1184-1207 (refusal拒答措辞)`
- `src/services/tools/toolExecution.ts:1589-1737 (工具执行catch统一转is_error)`
- `src/services/tools/toolExecution.ts:615-732 (zod+业务两级输入校验)`
- `src/utils/toolErrors.ts:5-132 (formatError截断+formatZodValidationError)`
- `src/utils/timeouts.ts:1-3 (bash 2min/10min超时)`
- `src/utils/ShellCommand.ts:135-141,323-327 (SIGTERM超时+treeKill)`
- `src/query.ts:788-825 (withhold暂扣机制)`
- `src/query.ts:1062-1256 (prompt-too-long/max-tokens多级恢复)`
- `src/query.ts:1258-1297 (死亡螺旋守卫)`
- `src/query.ts:893-953 (模型fallback)`
- `src/services/api/claude.ts:1868-1929,2337-2364 (流空闲看门狗+空响应检测)`
- `src/services/compact/autoCompact.ts:70,257-350 (autocompact熔断器)`
- `src/services/compact/compact.ts:225-291,450-491 (PTL截头重试)`
- `src/utils/messages.ts:5133-5460 (ensureToolResultPairing结构自愈)`
- `src/utils/messages.ts:207-240 (中断/取消措辞常量)`
- `src/utils/gracefulShutdown.ts:256-333,414-426 (信号处理+崩溃handler+失败保险)`
- `src/utils/conversationRecovery.ts:164-333 (resume清洗+中断检测)`
- `src/hooks/useCancelRequest.ts:87-266 (ESC/Ctrl+C处理)`
- `src/hooks/useExitOnCtrlCD.ts:45-95 (双击退出)`
- `src/screens/REPL.tsx:2174-2199 (onCancel abort)`
- `src/QueryEngine.ts:1009-1049 (结构化输出重试上限)`
- `src/utils/QueryGuard.ts:29-121 (并发重入守卫)`

## 详细发现

## 四条错误处理"轨道"

Claude Code 按"离模型多远"分层：越靠近模型循环越倾向"转成一条 tool_result/assistant 消息喂回继续跑"，越靠近进程边界越倾向"记日志+优雅退出"。贯穿全代码的设计口号是**死亡螺旋(death spiral)防护**——作者极度警惕"错误→注入更多token→再错误"的自激振荡。

## 1. API 重试与退避 (`withRetry.ts`)

async generator `withRetry()` 包在 `messages.create()` 外，SDK 自带重试被关掉(`claude.ts:1781 maxRetries:0`)改手写。退避 = `min(500×2^(n-1), 32000) + 0~25%抖动`，尊重 `Retry-After` 头(绕过封顶)，`for(attempt=1; attempt<=maxRetries+1)` 最多11次尝试(默认 `DEFAULT_MAX_RETRIES=10`，可 env 覆盖)，超过抛 `CannotRetryError`。

`shouldRetry`：看 `x-should-retry` 头优先；`APIConnectionError`/408/409/500+ 重试；429 仅非订阅用户重试；401 清缓存重试；403-revoked 重试。CCR 模式 401/403 视作瞬时抖动强制重试。

**529 专门逻辑**(容量级联防护，每次重试是3-10×网关放大)：只有前台白名单 querySource(`repl_main_thread`/`sdk`/`agent:*`/`compact`/`side_question`/`auto_mode`)才重试，其余立即放弃(打点 `tengu_api_529_background_dropped`)。连续529达 `MAX_529_RETRIES=3` 时：配了 fallbackModel 抛 `FallbackTriggeredError`(Opus→Sonnet)，否则抛 `REPEATED_529_ERROR_MESSAGE`。SDK 漏传529时用 `message.includes('"type":"overloaded_error"')` 兜底。

400 `max_tokens exceed context limit` 会被正则解析后重算 max_tokens 再 continue(不算失败)。认证错误(401/403/Bedrock/Vertex)会强制刷新 client 或清凭证缓存重试；ECONNRESET/EPIPE 陈旧 socket 关 keep-alive 重连。ant-only 的 `UNATTENDED_RETRY` 无限重试，封顶5min，长睡眠切30s块 yield 心跳防 idle。

## 2. 错误措辞 (`errors.ts:getAssistantMessageFromError`)

不可重试错误翻译成 `isApiErrorMessage:true` 的 assistant 消息，措辞随交互/非交互模式变化(交互模式加"Double press esc to go back")。关键原文常量：`API_ERROR_MESSAGE_PREFIX='API Error'`、`PROMPT_TOO_LONG_ERROR_MESSAGE='Prompt is too long'`、`API_TIMEOUT_ERROR_MESSAGE='Request timed out'`、`INVALID_API_KEY_ERROR_MESSAGE='Not logged in · Please run /login'`。工具配对400错误建议 `/rewind`。refusal 拒答给出 AUP 链接+建议换模型。`classifyAPIError` 映射 Datadog 标签。prompt-too-long 的原始带 token 数报文塞进 `errorDetails` 供 reactive compact 解析 gap。

## 3. 工具失败/超时/非法输入

工具异常**从不冒泡打断主循环**，全 catch 转 `is_error:true` 的 tool_result 包 `<tool_use_error>…</tool_use_error>`。两级输入校验：zod schema(`InputValidationError`) + 业务 `validateInput`。`formatError` 对 >10000 字符头尾各留5000中间截断；ShellError 特殊格式 `Exit code N`+stderr+stdout。MCP 认证错误更新 client 为 needs-auth。

**Bash 超时**：默认 `DEFAULT_TIMEOUT_MS=120_000`(2min)，最大 `600_000`(10min)，env 可调。超时触发 SIGTERM(码143)+`treeKill(SIGKILL码137)` 杀整棵进程树，报文 `Command timed out after X`。后台化后 file 模式有 sizeWatchdog 防写爆磁盘(注释提"768GB incident")。MCP 工具超时≈27.8h(基本不超时交底层)，连接30s。ripgrep 20s(WSL 60s)。

## 4. 前进保证（无语义级空转检测！）

**没有**"检测模型重复调同一工具"式 loop detector。前进靠一组硬上限(一堆"3")：`maxTurns`(超过 return max_turns)、token budget(带 diminishing-returns 早停)、`MAX_OUTPUT_TOKENS_RECOVERY_LIMIT=3`、`MAX_529_RETRIES=3`、`MAX_PTL_RETRIES=3`、`MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES=3`(熔断器)、`MAX_STRUCTURED_OUTPUT_RETRIES=5`。加各种单发闸(`hasAttemptedReactiveCompact`)。

**流空闲看门狗**(默认关，需 `CLAUDE_ENABLE_STREAM_WATCHDOG`)：90s 无 chunk 中止流转非流式回退；被动 stall 检测(30s，仅打点)始终开。空响应/半截流检测(`!partialMessage || (newMessages.length===0 && !stopReason)`)触发非流式兜底。`QueryGuard` 同步状态机 idle→dispatching→running 防重入。

## 5. 主循环可恢复状态机 (`query.ts`)

核心技巧 **withhold(暂扣)**：prompt-too-long/media-size/max-output-tokens 三类错误在流式阶段先不 yield 给 SDK(消费者见 error 字段就终止会话)，等确认恢复路径能否救。

max_output_tokens 两段恢复：先升配到 `ESCALATED_MAX_TOKENS=64_000` 同请求重发，再多轮续写(注入 meta 消息"Output token limit hit. Resume directly…")3次，用尽才 yield。模型 fallback 在内层 catch 处理：切模型、补孤儿 tool_result、清累积重建 executor、ant 模式 stripSignatureBlocks(thinking 签名与模型绑定)。顶层 catch 保证 `yieldMissingToolResultBlocks` 给已发 tool_use 补 is_error 结果。

死亡螺旋守卫：最后一条是 API 错误时跳过 stop hooks；stop-hook blocking 续跑故意保留 `hasAttemptedReactiveCompact` 不重置(注释"burning thousands of API calls")。

## 6. prompt-too-long 多级恢复

413 被扣后阶梯：collapse drain → reactive compact → 都救不了 yield 错误且不 fall through stop hooks。压缩自身 PTL(CC-1180) 用 `truncateHeadForPTLRetry` 按 token gap 丢最老 API-round 组，插标记 `[earlier conversation truncated…]`，3次用尽抛 `Conversation too long. Press esc twice…`。压缩流式重试2次。

## 7. 对话结构自愈 (`ensureToolResultPairing`)

每次发 API 前修复会导致400死锁的损坏：缺失 tool_result 注入 `[Tool result missing due to internal error]`；重复 tool_use id(CC-1212)跨消息去重；孤儿 tool_result 剥离；孤儿 server_tool_use 剥离补 `[Tool use interrupted]`。严格模式抛错拒绝注入合成占位(防污染训练数据 inc-4977)。

## 8. 崩溃恢复

`gracefulShutdown`：SIGINT/SIGTERM(143)/SIGHUP(129)+孤儿TTY探测(30s查stdout.writable)。`uncaughtException`/`unhandledRejection` 只记日志不崩。失败保险定时器 `max(5s, hookBudget+3.5s)` 强制 forceExit，EIO 死终端回退 SIGKILL，退出前打印 `claude --resume <id>`。会话恢复走 JSONL transcript 清洗(filterUnresolvedToolUses/filterOrphanedThinking/filterWhitespace)，中断检测自动追加 `'Continue from where you left off.'`。

## 9. 中断 (Ctrl+C/ESC)

本质是 `abortController.abort(reason)`，reason 区分语义(`user-cancel`/`interrupt`/`background`)。ESC=chat:cancel 优先取消在途任务再 pop 队列；Ctrl+C=app:interrupt 先 interrupt 再双击(800ms)退出；Ctrl+X Ctrl+K 两段(3s)杀 agents。中断落地时 consume `streamingToolExecutor.getRemainingResults()` 生成合成 tool_result，reason='interrupt'(submit-interrupt)时跳过插中断消息。措辞常量：`INTERRUPT_MESSAGE='[Request interrupted by user]'`、`CANCEL_MESSAGE`、`REJECT_MESSAGE`、`NO_RESPONSE_REQUESTED`。`sleep` 是 abort-responsive 的，退避不拖住中断。用户 abort 与 SDK 内部超时靠 `signal.aborted` 区分。

## 关键代码片段


```
// src/services/api/withRetry.ts:530-548 — 指数退避+25%抖动+Retry-After优先
export function getRetryDelay(attempt, retryAfterHeader?, maxDelayMs = 32000): number {
  if (retryAfterHeader) {
    const seconds = parseInt(retryAfterHeader, 10)
    if (!isNaN(seconds)) return seconds * 1000
  }
  const baseDelay = Math.min(BASE_DELAY_MS * Math.pow(2, attempt - 1), maxDelayMs)
  const jitter = Math.random() * 0.25 * baseDelay
  return baseDelay + jitter
}
```


```
// src/services/api/withRetry.ts:52-54 — 关键上限
const DEFAULT_MAX_RETRIES = 10   // env CLAUDE_CODE_MAX_RETRIES 可覆盖
const MAX_529_RETRIES = 3        // 连续529达3次触发fallback/报错
export const BASE_DELAY_MS = 500
```


```
// src/query.ts:1223-1229 — max_output_tokens 多轮续写恢复消息(原文)
const recoveryMessage = createUserMessage({
  content:
    `Output token limit hit. Resume directly — no apology, no recap of what you were doing. ` +
    `Pick up mid-thought if that is where the cut happened. Break remaining work into smaller pieces.`,
  isMeta: true,
})
```


```
// src/query.ts:1258-1265 — 死亡螺旋守卫：API错误时跳过stop hooks
if (lastMessage?.isApiErrorMessage) {
  void executeStopFailureHooks(lastMessage, toolUseContext)
  return { reason: 'completed' }
}
```


```
// src/services/tools/toolExecution.ts:1691-1726 — 工具错误统一转 is_error 塞回
const content = formatError(error)
const isInterrupt = error instanceof AbortError
// … runPostToolUseFailureHooks …
return [{ message: createUserMessage({
  content: [{ type: 'tool_result', content, is_error: true, tool_use_id: toolUseID }],
  toolUseResult: `Error: ${content}`, … }) }]
```


```
// src/utils/messages.ts:207-240 — 中断/取消措辞常量(原文)
export const INTERRUPT_MESSAGE = '[Request interrupted by user]'
export const INTERRUPT_MESSAGE_FOR_TOOL_USE = '[Request interrupted by user for tool use]'
export const CANCEL_MESSAGE = "The user doesn't want to take this action right now. STOP what you are doing and wait for the user to tell you how to proceed."
export const NO_RESPONSE_REQUESTED = 'No response requested.'
```


```
// src/utils/timeouts.ts:1-3 — bash 超时
const DEFAULT_TIMEOUT_MS = 120_000 // 2 minutes (env BASH_DEFAULT_TIMEOUT_MS)
const MAX_TIMEOUT_MS     = 600_000 // 10 minutes (env BASH_MAX_TIMEOUT_MS)
```


```
// src/services/api/claude.ts:1877-1879 — 流空闲看门狗(默认关)
const STREAM_IDLE_TIMEOUT_MS = parseInt(process.env.CLAUDE_STREAM_IDLE_TIMEOUT_MS || '', 10) || 90_000
const STREAM_IDLE_WARNING_MS = STREAM_IDLE_TIMEOUT_MS / 2
```


```
// src/services/compact/autoCompact.ts:257-265 — autocompact 熔断器
if (tracking?.consecutiveFailures !== undefined &&
    tracking.consecutiveFailures >= MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES /*=3*/) {
  return { wasCompacted: false }  // 别再拿注定失败的压缩锤API
}
```


```
// src/utils/messages.ts:246-247 — 缺失tool_result合成占位符
export const SYNTHETIC_TOOL_RESULT_PLACEHOLDER = '[Tool result missing due to internal error]'
```


```
// src/utils/gracefulShutdown.ts:417-426 — 失败保险强制退出定时器
failsafeTimer = setTimeout(code => {
  cleanupTerminalModes(); printResumeHint(); forceExit(code)
}, Math.max(5000, sessionEndTimeoutMs + 3500), exitCode)
failsafeTimer.unref()
```

## 值得学习 / 出乎意料

1) withhold(暂扣)机制很精妙：可恢复错误(PTL/media/max-tokens)在流式阶段先不 yield 给 SDK 消费者(cowork/desktop 见 error 字段就终止会话)，但仍 push 进 assistantMessages 供恢复检查——把"错误对外可见性"和"错误内部可用性"解耦。2) 到处是"死亡螺旋"注释和守卫，作者显然被"error→hook 注入 token→retry→error"的自激振荡烧过大量 API 调用(注释"burning thousands of API calls")。3) 一堆恢复上限都是"3"(529/PTL/max-tokens-recovery/autocompact-failures)，像是经验值。4) 持久重试用 attempt 钳位技巧让 for 循环永不终止，真实计数走独立 persistentAttempt，长睡眠切块 yield 心跳防 host 判 idle。5) thinking 签名与模型绑定，fallback 前必须 stripSignatureBlocks 否则 400。6) ensureToolResultPairing 是对话损坏的核心自愈层，处理了 CC-1212(重复id)/CC-1180 等一堆真实 incident 编号。7) SDK 用户 abort 与 SDK 内部超时靠 signal.aborted 区分——APIUserAbortError 语义重载了。8) minified 构建下类名被改名，abort 判定必须用 instanceof 而非 name 匹配。

## 没做的事 / 缺口

1) 没有语义级空转/循环检测：不检测模型是否重复调用同一工具或原地打转。前进保证完全靠硬上限计数器(maxTurns/token budget/一堆"3")和单发闸，而非"检测到重复行为就干预"。2) 流空闲看门狗默认关闭(需 CLAUDE_ENABLE_STREAM_WATCHDOG)，默认只有被动 stall 打点，真正的连接静默挂死防护要手动开。3) 崩溃恢复不是自动重启进程续跑，而是下次手动 --resume 时清洗 transcript+注入 'Continue from where you left off'；自动续跑只在 SDK/bridge 的 gateway-restart 场景。4) 沙箱本体不在本仓库(@anthropic-ai/sandbox-runtime)，沙箱违规的错误恢复看不到。5) 没有全局的"错误预算/错误率熔断"概念(除了 529 前台白名单和 autocompact 熔断器这两处局部熔断)。6) reactiveCompact.ts 在当前 checkout 是 stub(只有 runReactiveCompact 恒等函数)，真实实现被 feature gate 且未还原完整。
