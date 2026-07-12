# 05 · State & Context — Claude Code 源码深挖

> 目标仓库：`/home/lsy/project_set/playground/WTFisHarness/claudecode-src`（`@anthropic-ai/claude-code` sourcemap 还原树）
> 主题：上下文如何组装成消息数组 / working context vs durable state / 压缩触发与实现 / 阈值 / 会话持久化 / resume & fork / 历史裁剪
> 所有行号基于当前 checkout，路径相对 `claudecode-src/`。

---

## 0. 一句话结论

Claude Code **没有** "context assembler" 这样一个统一对象。上下文是**一条 8 段的流水线**：
REPL 的 `messages: Message[]`（含 UI-only 消息） → `getMessagesAfterCompactBoundary` 切片 → 工具结果预算 → snip → microcompact → context-collapse → autocompact → `prependUserContext` → `normalizeMessagesForAPI` → `ensureToolResultPairing` → `addCacheBreakpoints` → API `MessageParam[]`。
每一段都是一个**纯函数式的 Message[] → Message[] 变换**，串在 `src/query.ts` 的 `while(true)` 里。
持久化是 **append-only JSONL + parentUuid 单亲链表**（不是事件日志，也不是快照），resume 就是"从最新叶子回溯到根"，fork 就是"换个 sessionId 重写一遍"。

---

## 1. 上下文的六个来源（组装成什么）

### 1.1 `Message` 是内存里的"超集"，不是 API 消息

`src/types/message.ts` 里的 `Message` 联合类型远比 API 的 `MessageParam` 大：`user` / `assistant` / `attachment` / `system`（多个 subtype：`compact_boundary`、`microcompact_boundary`、`api_error`、`local_command`…） / `progress` / `tombstone`。
其中 **`progress` 永远不落盘也不发给模型**；`system` 里只有 `local_command` 会被转成 user 消息发给 API，其余全部在 `normalizeMessagesForAPI` 里被过滤掉。

`src/utils/sessionStorage.ts:139` 定义了"什么算 transcript 消息"：

```ts
// src/utils/sessionStorage.ts:139
export function isTranscriptMessage(entry: Entry): entry is TranscriptMessage {
  return (
    entry.type === 'user' ||
    entry.type === 'assistant' ||
    entry.type === 'attachment' ||
    entry.type === 'system'
  )
}
```

`src/utils/sessionStorage.ts:154` 定义"什么参与 parentUuid 链"：`isChainParticipant(m) => m.type !== 'progress'`。

### 1.2 System prompt：字符串数组，不是单个字符串

`SystemPrompt` 全程是 `string[]`（`src/utils/systemPromptType.ts`），分段是为了 **prompt cache 断点**。
`src/constants/prompts.ts:444` 的 `getSystemPrompt()` 返回分段数组；`src/constants/prompts.ts:114` 有一个哨兵字符串：

```ts
// src/constants/prompts.ts:114
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY =
  '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```

它在 `getSystemPrompt` 里被插入（`prompts.ts:573`，只在 `shouldUseGlobalCacheScope()` 时），后续 `splitSysPromptPrefix` 用它把 system prompt 切成"全局可缓存前缀"和"会话动态后缀"。

### 1.3 `systemContext` vs `userContext` — 两个方向的注入

这是本主题最容易看漏的一处设计。`src/context.ts` 里有两个 memoized 函数，**注入位置完全不同**：

| | 函数 | 内容 | 注入到哪 |
|---|---|---|---|
| systemContext | `getSystemContext()` `src/context.ts:116` | `gitStatus`（branch / main branch / git user / `status --short` / 最近 5 条 commit），可选 `cacheBreaker` | **追加到 system prompt 末尾** |
| userContext | `getUserContext()` `src/context.ts:155` | `claudeMd`（CLAUDE.md 全家桶）、`currentDate` | **作为第一条 `isMeta` user 消息 prepend 到 messages 数组** |

组装代码分别在 `src/utils/api.ts`：

```ts
// src/utils/api.ts:437
export function appendSystemContext(
  systemPrompt: SystemPrompt,
  context: { [k: string]: string },
): string[] {
  return [
    ...systemPrompt,
    Object.entries(context)
      .map(([key, value]) => `${key}: ${value}`)
      .join('\n'),
  ].filter(Boolean)
}

// src/utils/api.ts:449
export function prependUserContext(
  messages: Message[],
  context: { [k: string]: string },
): Message[] {
  if (process.env.NODE_ENV === 'test') {
    return messages
  }
  if (Object.entries(context).length === 0) {
    return messages
  }
  return [
    createUserMessage({
      content: `<system-reminder>\nAs you answer the user's questions, you can use the following context:\n${Object.entries(
        context,
      )
        .map(([key, value]) => `# ${key}\n${value}`)
        .join('\n')}

      IMPORTANT: this context may or may not be relevant to your tasks. You should not respond to this context unless it is highly relevant to your task.\n</system-reminder>\n`,
      isMeta: true,
    }),
    ...messages,
  ]
}
```

关键结论：**CLAUDE.md 不在 system prompt 里，它是一条 `<system-reminder>` 包裹的 meta user 消息，每次请求重新 prepend，且不入 transcript**（因为它是在 `deps.callModel(...)` 调用点现场拼的，见 `src/query.ts:660`）。
git status 则真的进 system prompt。两者都 memoized（进程内一次），`getSystemPromptInjection` 变更时清缓存（`src/context.ts:29-34`），compact 之后也强制清 `getUserContext.cache`（`src/services/compact/postCompactCleanup.ts`）。

git status 的截断阈值：`MAX_STATUS_CHARS = 2000`（`src/context.ts:20`），超了追加 `... (truncated because it exceeds 2k characters...)`。

### 1.4 Attachments — 真正的 "working context"

`src/utils/attachments.ts`（**3,997 行**）是每一轮往上下文里塞"当前世界状态"的地方。`Attachment` 联合类型从 `src/utils/attachments.ts:440` 开始，几十种：`file` / `edited_text_file` / `selected_lines_in_ide` / `opened_file_in_ide` / `todo_reminder` / `task_reminder` / `nested_memory` / `diagnostics` / `lsp_diagnostics` / `skill_listing` / `skill_discovery` / `plan_mode` / `plan_mode_exit` / `queued_commands` / `date_change` / `deferred_tools_delta` / `agent_listing_delta` / `mcp_instructions_delta` / `teammate_mailbox` / `compaction_reminder` / `context_efficiency` / `token_usage` …

`getAttachments()` @ `src/utils/attachments.ts:743` 把它们分三组并行算（**总超时 1 秒**，`attachments.ts:766-768`）：
1. `userInputAttachments` —— 依赖用户这次输入（@-mention 文件、MCP resource、agent mention、turn-0 skill discovery）
2. `allThreadAttachments` —— 主线程和子代理都跑（changed_files、nested_memory、skill_listing、plan_mode、todo_reminders、queued_commands、`*_delta`…）
3. `mainThreadAttachments` —— 只有主线程跑（IDE 选区、diagnostics、output_style、token_usage、budget_usd…）

每个 getter 用 `maybe(label, f)`（`attachments.ts:1005`）包裹：**任何一个 attachment 计算抛错都不会炸掉整轮**，只 log 并返回 `[]`。5% 采样打 `tengu_attachment_compute_duration`。

**Attachment 在循环中被消费两次**：
- 用户提交时（REPL / print.ts 走 `getAttachmentMessages`）
- **每轮工具执行完之后**，`src/query.ts:1580`：
```ts
// src/query.ts:1580
    for await (const attachment of getAttachmentMessages(
      null,
      updatedToolUseContext,
      null,
      queuedCommandsSnapshot,
      [...messagesForQuery, ...assistantMessages, ...toolResults],
      querySource,
    )) {
      yield attachment
      toolResults.push(attachment)
    }
```
也就是说**每一次 tool round-trip 之后，都会重新体检一遍世界（文件改了没、todo 变了没、诊断有没有新错误），把 delta 作为 attachment 追加**。这就是 Claude Code 的 "working context 刷新" 机制 —— 不是重建，是 append delta。

`delta` 类 attachment（`getDeferredToolsDeltaAttachment` @1455、`getAgentListingDeltaAttachment` @1490、`getMcpInstructionsDeltaAttachment` @1559）会 diff 已有 messages，**只宣告新增部分**，专门为了不炸 prompt cache。

### 1.5 memdir / relevant memories — 异步预取

`src/query.ts:301`：
```ts
  using pendingMemoryPrefetch = startRelevantMemoryPrefetch(
    state.messages,
    state.toolUseContext,
  )
```
`using` 声明（explicit resource management）保证任何退出路径都 dispose。每轮 user turn 触发一次（不是每 iteration），在 `src/query.ts:1599-1614` 消费：**只在 settled 时消费，从不阻塞**；没 settle 就等下一轮 iteration 再试。消费时用 `filterDuplicateMemoryAttachments(..., toolUseContext.readFileState)` 去掉模型已经自己 Read 过的记忆文件。

### 1.6 ToolUseContext 里的隐式 working state

`src/Tool.ts:158` 的 `ToolUseContext` 携带一批**不进 messages 但影响上下文的可变状态**：
- `readFileState: FileStateCache`（`Tool.ts:181`）—— LRU，记录每个文件读过的内容+mtime。**compact 时被清空并用来决定重放哪些文件**（`compact.ts:517-521`）
- `loadedNestedMemoryPaths: Set<string>`（`Tool.ts:218` 附近）
- `contentReplacementState`（工具结果预算的冻结状态）
- `messages`（每轮被覆盖为 `messagesForQuery`，`src/query.ts:546-549`）

---

## 2. 组装流水线：query.ts 里的 8 段变换

这是本主题的核心。`src/query.ts` 的 `while (true)`（@307）每次迭代都重跑下面这条链。

```ts
// src/query.ts:365
    let messagesForQuery = [...getMessagesAfterCompactBoundary(messages)]
```
**第 1 段：压缩边界切片。** 见 §5.1。

```ts
// src/query.ts:379
    messagesForQuery = await applyToolResultBudget(
      messagesForQuery,
      toolUseContext.contentReplacementState,
      persistReplacements ? records => void recordContentReplacement(...) : undefined,
      new Set(
        toolUseContext.options.tools
          .filter(t => !Number.isFinite(t.maxResultSizeChars))
          .map(t => t.name),
      ),
    )
```
**第 2 段：单条 user 消息的 tool_result 聚合预算。** 见 §4。

```ts
// src/query.ts:400-410
    let snipTokensFreed = 0
    if (feature('HISTORY_SNIP')) {
      const snipResult = snipModule!.snipCompactIfNeeded(messagesForQuery)
      messagesForQuery = snipResult.messages
      snipTokensFreed = snipResult.tokensFreed
      if (snipResult.boundaryMessage) { yield snipResult.boundaryMessage }
    }
```
**第 3 段：snip（模型自己用 SnipTool 主动删中段历史）。** ant-only。

```ts
// src/query.ts:414
    const microcompactResult = await deps.microcompact(
      messagesForQuery, toolUseContext, querySource,
    )
    messagesForQuery = microcompactResult.messages
```
**第 4 段：microcompact。** 见 §5.3。

```ts
// src/query.ts:440
    if (feature('CONTEXT_COLLAPSE') && contextCollapse) {
      const collapseResult = await contextCollapse.applyCollapsesIfNeeded(...)
      messagesForQuery = collapseResult.messages
    }
```
**第 5 段：context collapse。** ant-only，注释里写得很直白：*"Runs BEFORE autocompact so that if collapse gets us under the autocompact threshold, autocompact is a no-op and we keep granular context instead of a single summary."*（`query.ts:428-439`）

```ts
// src/query.ts:449
    const fullSystemPrompt = asSystemPrompt(
      appendSystemContext(systemPrompt, systemContext),
    )
// src/query.ts:454
    const { compactionResult, consecutiveFailures } = await deps.autocompact(
      messagesForQuery, toolUseContext,
      { systemPrompt, userContext, systemContext, toolUseContext,
        forkContextMessages: messagesForQuery },
      querySource, tracking, snipTokensFreed,
    )
```
**第 6 段：autocompact。** 见 §5.2。压缩成功后：

```ts
// src/query.ts:528
      const postCompactMessages = buildPostCompactMessages(compactionResult)
      for (const message of postCompactMessages) { yield message }
      messagesForQuery = postCompactMessages
```

```ts
// src/query.ts:659-661
          for await (const message of deps.callModel({
            messages: prependUserContext(messagesForQuery, userContext),
            systemPrompt: fullSystemPrompt,
            ...
```
**第 7 段：userContext prepend + 调 API。**

**第 8 段在 API 层**（`src/services/api/claude.ts`）：
```ts
// src/services/api/claude.ts:1266
  let messagesForAPI = normalizeMessagesForAPI(messages, filteredTools)
// :1301
  messagesForAPI = ensureToolResultPairing(messagesForAPI)
// :1304-1306
  if (!betas.includes(ADVISOR_BETA_HEADER)) {
    messagesForAPI = stripAdvisorBlocks(messagesForAPI)
  }
// :1312
  messagesForAPI = stripExcessMediaItems(messagesForAPI, API_MAX_MEDIA_PER_REQUEST)
```
然后 system prompt 最终拼装（`claude.ts:1358-1369`）：`getAttributionHeader(fingerprint)` + `getCLISyspromptPrefix(...)` + `...systemPrompt` + advisor/chrome 指令，再 `buildSystemPromptBlocks`（`claude.ts:3213`）切成带 `cache_control` 的 `TextBlockParam[]`。最后 `addCacheBreakpoints`（`claude.ts:1701` 调用，`claude.ts:3063` 定义）把 `Message[]` 变成 API 的 `MessageParam[]`。

### 2.1 `normalizeMessagesForAPI` — 380 行的脏活

`src/utils/messages.ts:1989`。这是从内存 `Message[]` 到 API 消息的唯一通道，做的事情（按顺序）：

1. `reorderAttachmentsForAPI(messages)` + 过滤 `isVirtual` 消息（`messages.ts:1999-2001`）
2. 建 "strip map"：如果某条合成 API-error 消息说的是 "PDF too large / image too large / request too large"，就往回找最近的 `isMeta` user 消息，**把它里面的 `document` / `image` 块永久剔除**，避免每轮重发（`messages.ts:2003-2054`）
3. 丢弃 `progress`、非 `local_command` 的 `system`、合成 error 消息（`messages.ts:2057-2075`）
4. `system(local_command)` → 转成 user 消息并 merge 进上一条 user（`messages.ts:2078-2093`）
5. **合并连续 user 消息**（注释：*"Bedrock doesn't support multiple user messages in a row"*，`messages.ts:2095-2097`）
6. 按 tool-search 开关 strip `tool_reference` 块 / strip `caller` 字段
7. assistant 消息：`normalizeToolInputForAPI` 规范化 tool_use input；**按 `message.id` 向后合并 split 的 assistant 记录**（并行 tool_use 时流式会 emit 多条同 id 的 assistant，`messages.ts:2246-2264`）
8. `attachment` → `normalizeAttachmentForAPI` → 可能被 `ensureSystemReminderWrap` 包 `<system-reminder>`，然后 merge 进上一条 user
9. `filterOrphanedThinkingOnlyMessages` → `filterTrailingThinkingFromLastAssistant` → `filterWhitespaceOnlyAssistantMessages` → `ensureNonEmptyAssistantContent`（`messages.ts:2307-2325`，注释明确承认这套 multi-pass 很脆：*"These multi-pass normalizations are inherently fragile — each pass can create conditions a prior pass was meant to handle."*）
10. `sanitizeErrorToolResultContent`
11. HISTORY_SNIP 开时给每条 user 消息尾巴打 `[id:xxx]` 标签（供 SnipTool 引用，`messages.ts:2351-2364`）
12. `validateImagesForAPI(sanitized)`

### 2.2 Prompt cache 断点：**整个请求只有一个 message-level `cache_control`**

```ts
// src/services/api/claude.ts:3078-3089
  // Exactly one message-level cache_control marker per request. Mycro's
  // turn-to-turn eviction (page_manager/index.rs: Index::insert) frees
  // local-attention KV pages at any cached prefix position NOT in
  // cache_store_int_token_boundaries. With two markers the second-to-last
  // position is protected and its locals survive an extra turn even though
  // nothing will ever resume from there — with one marker they're freed
  // immediately. For fire-and-forget forks (skipCacheWrite) we shift the
  // marker to the second-to-last message: that's the last shared-prefix
  // point, so the write is a no-op merge on mycro (entry already exists)
  // and the fork doesn't leave its own tail in the KVCC. Dense pages are
  // refcounted and survive via the new hash either way.
  const markerIndex = skipCacheWrite ? messages.length - 2 : messages.length - 1
```
这段注释泄露了服务端 KV cache 实现（"Mycro"、`page_manager/index.rs`）。**Prompt cache 是整个上下文管理的隐形约束**：几乎所有压缩策略的设计取舍（cached microcompact、delta attachment、beta header sticky latch、compact 时的 cache prefix 共享）都是围绕"不要炸 cache"。

---

## 3. Working context vs Durable state — 怎么区分的

这个项目**没有明确的 "durable state" 抽象**，但事实上分成四层：

| 层 | 载体 | 生命周期 | 代码 |
|---|---|---|---|
| **① 一次 API 请求的 working context** | `messagesForQuery`（局部变量）+ `fullSystemPrompt` | 一次 iteration | `src/query.ts:365-661` |
| **② 会话内存态** | `state.messages`（query loop）/ `QueryEngine.mutableMessages`（`src/QueryEngine.ts:186`）/ REPL 的 `messages` state | 进程存活期 | `src/QueryEngine.ts:184-207` |
| **③ 会话磁盘态（durable）** | `~/.claude/projects/<slug>/<sessionId>.jsonl`，append-only | 跨进程，永久（`cleanupPeriodDays` 前） | `src/utils/sessionStorage.ts` |
| **④ 全局 durable 配置** | `~/.claude.json`（`src/utils/config.ts`，1817 行，含 auth）、`settings.json` 分层（user/project/local/managed）、`CLAUDE.md`、`~/.claude/memdir/`、plans、`~/.claude/projects/<slug>/<sessionId>/tool-results/*.txt` | 跨会话 | `src/utils/config.ts` / `src/utils/settings/` |

配置根目录：
```ts
// src/utils/envUtils.ts:7
export const getClaudeConfigHomeDir = memoize(
  (): string => {
    return (
      process.env.CLAUDE_CONFIG_DIR ?? join(homedir(), '.claude')
    ).normalize('NFC')
  },
  () => process.env.CLAUDE_CONFIG_DIR,
)
```

**层 ① 和层 ② 之间的差是"每轮重算的东西"**：attachments、userContext、systemContext、压缩变换。这些**大多不写回 ②**（例外：压缩的 boundary/summary 会被 `yield` 出去，REPL 接住后替换整个 messages 数组）。
**层 ② 和层 ③ 之间的差是"UI-only 的东西"**：`progress` 消息、`isVirtual` 消息不落盘。

值得注意的一个**反直觉设计**：`prependUserContext` 注入的 CLAUDE.md 消息**既不在 ② 也不在 ③**——它只在 ① 存在，每轮现造。所以 transcript 里看不到 CLAUDE.md，resume 时也是重新读盘。

---

## 4. 历史裁剪之一：tool_result 预算（非 LLM 的硬裁剪）

这是**最先跑、最便宜**的裁剪，完全不需要调模型。

常量在 `src/constants/toolLimits.ts`：
```ts
export const DEFAULT_MAX_RESULT_SIZE_CHARS = 50_000        // 单个 tool result 超过就落盘
export const MAX_TOOL_RESULT_TOKENS = 100_000
export const BYTES_PER_TOKEN = 4
export const MAX_TOOL_RESULT_BYTES = 400_000               // = 100_000 * 4
export const MAX_TOOL_RESULTS_PER_MESSAGE_CHARS = 200_000  // 单条 user 消息内所有 tool_result 的聚合预算
```

`enforceToolResultBudget`（`src/utils/toolResultStorage.ts:769`）的语义（注释 743-768）：
- **按 user 消息独立计算**（一轮并行工具的所有 tool_result 是一条 user 消息）。"一条 150K 在这轮、一条 150K 在下轮" → 两条都不动。
- 超预算时，**把该消息里最大的 FRESH（从没发给模型过的）结果落盘**到 `<projectDir>/<sessionId>/tool-results/<id>.txt`，替换成 `<persisted-output>` + 2000 字节预览 + 文件路径（`PREVIEW_SIZE_BYTES = 2000`，`toolResultStorage.ts:109`）。
- **一旦模型见过某个结果的原文，它的命运就被冻结**（`seenIds`）——以后永远不会被替换，因为那会炸 prompt cache。
- 已替换的结果每轮**从缓存的 preview 字符串按字节重放**（零 I/O，byte-identical）。

opt-out：工具声明 `maxResultSizeChars: Infinity`（Read 就是这样，`toolResultStorage.ts:59-64`，理由：*"persisting its output to a file the model reads back with Read is circular"*）。

运行时可调：GrowthBook `tengu_hawthorn_window`（`getPerMessageBudgetLimit()` @ `toolResultStorage.ts:421`）、`tengu_satin_quoll`（per-tool 阈值覆盖 @ `toolResultStorage.ts:43`）、总开关 `tengu_hawthorn_steeple`（`provisionContentReplacementState()` @ `toolResultStorage.ts:447`）。

**这些决策会写进 transcript**（`recordContentReplacement`，`src/query.ts:379-388`），resume 时用 `reconstructContentReplacementState`（`toolResultStorage.ts:960`）重建，**保证 resume 后 prompt 前缀 byte-identical，cache 不断**。

---

## 5. 压缩：五种策略，全部不互斥

`src/services/compact/` 一共 3,983 行 / 15 个文件，但**其中 5 个是空壳 stub**（见 §9）。

### 5.1 压缩边界（compact boundary）—— 最基础的裁剪原语

```ts
// src/utils/messages.ts:4608
export function isCompactBoundaryMessage(
  message: Message | NormalizedMessage,
): message is SystemCompactBoundaryMessage {
  return message?.type === 'system' && message.subtype === 'compact_boundary'
}

// src/utils/messages.ts:4618
export function findLastCompactBoundaryIndex<T extends Message | NormalizedMessage>(
  messages: T[],
): number {
  // Scan backwards to find the most recent compact boundary
  for (let i = messages.length - 1; i >= 0; i--) {
    const message = messages[i]
    if (message && isCompactBoundaryMessage(message)) {
      return i
    }
  }
  return -1 // No boundary found
}

// src/utils/messages.ts:4643
export function getMessagesAfterCompactBoundary<T extends Message | NormalizedMessage>(
  messages: T[], options?: { includeSnipped?: boolean },
): T[] {
  const boundaryIndex = findLastCompactBoundaryIndex(messages)
  const sliced = boundaryIndex === -1 ? messages : messages.slice(boundaryIndex)
  if (!options?.includeSnipped && feature('HISTORY_SNIP')) {
    const { projectSnippedView } = require('../services/compact/snipProjection.js')
    return projectSnippedView(sliced as Message[]) as T[]
  }
  return sliced
}
```

**核心机制：压缩不删消息，只插一个 boundary 标记，然后所有 model-facing 路径都从最后一个 boundary 开始切片。**
REPL 在非 fullscreen 模式下会真的把 messages 数组换成 `[boundaryMessage]`（`src/screens/REPL.tsx:2631`），fullscreen 模式保留一个 compact-interval 的 scrollback（`REPL.tsx:2627`）。

压缩后的消息数组由 `buildPostCompactMessages` 固定顺序拼出：
```ts
// src/services/compact/compact.ts:330
export function buildPostCompactMessages(result: CompactionResult): Message[] {
  return [
    result.boundaryMarker,
    ...result.summaryMessages,
    ...(result.messagesToKeep ?? []),
    ...result.attachments,
    ...result.hookResults,
  ]
}
```

### 5.2 Autocompact — 主力，阈值全在这里

**文件：`src/services/compact/autoCompact.ts`（351 行）**

```ts
// src/services/compact/autoCompact.ts:28-30
// Reserve this many tokens for output during compaction
// Based on p99.99 of compact summary output being 17,387 tokens.
const MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000

// src/services/compact/autoCompact.ts:62-65
export const AUTOCOMPACT_BUFFER_TOKENS = 13_000
export const WARNING_THRESHOLD_BUFFER_TOKENS = 20_000
export const ERROR_THRESHOLD_BUFFER_TOKENS = 20_000
export const MANUAL_COMPACT_BUFFER_TOKENS = 3_000

// src/services/compact/autoCompact.ts:67-70
// Stop trying autocompact after this many consecutive failures.
// BQ 2026-03-10: 1,279 sessions had 50+ consecutive failures (up to 3,272)
// in a single session, wasting ~250K API calls/day globally.
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3
```

阈值计算链条：

```ts
// src/services/compact/autoCompact.ts:33
export function getEffectiveContextWindowSize(model: string): number {
  const reservedTokensForSummary = Math.min(
    getMaxOutputTokensForModel(model),
    MAX_OUTPUT_TOKENS_FOR_SUMMARY,
  )
  let contextWindow = getContextWindowForModel(model, getSdkBetas())

  const autoCompactWindow = process.env.CLAUDE_CODE_AUTO_COMPACT_WINDOW
  if (autoCompactWindow) {
    const parsed = parseInt(autoCompactWindow, 10)
    if (!isNaN(parsed) && parsed > 0) {
      contextWindow = Math.min(contextWindow, parsed)
    }
  }
  return contextWindow - reservedTokensForSummary
}

// src/services/compact/autoCompact.ts:72
export function getAutoCompactThreshold(model: string): number {
  const effectiveContextWindow = getEffectiveContextWindowSize(model)
  const autocompactThreshold = effectiveContextWindow - AUTOCOMPACT_BUFFER_TOKENS
  // Override for easier testing of autocompact
  const envPercent = process.env.CLAUDE_AUTOCOMPACT_PCT_OVERRIDE
  ...
  return autocompactThreshold
}
```

**具体数字（200k 模型，Opus-4.6 max output 64k → reserve min(64k, 20k) = 20k）：**
- context window = 200,000（`src/utils/context.ts:9` `MODEL_CONTEXT_WINDOW_DEFAULT = 200_000`）
- effective window = 200,000 − 20,000 = **180,000**
- **autocompact 阈值 = 180,000 − 13,000 = 167,000 tokens ≈ 有效窗口的 92.8%（真实窗口的 83.5%）**
- warning 阈值 = 167,000 − 20,000 = **147,000**
- error 阈值 = 同上 = **147,000**（`ERROR_THRESHOLD_BUFFER_TOKENS` 和 `WARNING_...` 都是 20_000，两者当前相等）
- **blocking limit = 180,000 − 3,000 = 177,000**（只在 autocompact 关闭时生效，留 3k 给用户手动 `/compact`）

1M 窗口（`[1m]` 后缀模型，`src/utils/context.ts:35-40 has1mContext`）：effective = 980,000，autocompact 阈值 = **967,000**。

Env 覆盖：`CLAUDE_CODE_AUTO_COMPACT_WINDOW`（压小 window）、`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`（按百分比，取 min）、`CLAUDE_CODE_BLOCKING_LIMIT_OVERRIDE`（`autoCompact.ts:127`）、`DISABLE_COMPACT` / `DISABLE_AUTO_COMPACT`（`autoCompact.ts:147-158`）、config `autoCompactEnabled`。

**token 怎么数的：** `tokenCountWithEstimation(messages)`（`src/utils/tokens.ts:226`）——**不是重新 tokenize**，而是"最后一条带 usage 的 assistant 消息的 `input+output+cache_creation+cache_read`，加上它之后所有消息的粗估"。粗估在 `src/services/tokenEstimation.ts`。有个精妙处理：并行 tool_use 时流式会 split 出多条同 `message.id` 的 assistant 记录，要往回走到**第一条同 id 的 sibling** 才不会漏算中间交错的 tool_result（`tokens.ts:232-252`，注释 214-224 解释得很清楚）。

`shouldAutoCompact`（`autoCompact.ts:160`）的**递归防护**很关键：
```ts
  // Recursion guards. session_memory and compact are forked agents that
  // would deadlock.
  if (querySource === 'session_memory' || querySource === 'compact') {
    return false
  }
```
以及 CONTEXT_COLLAPSE / REACTIVE_COMPACT 开启时会**主动关掉 proactive autocompact**（`autoCompact.ts:179-223`），注释解释了为什么：collapse 在 90% commit、95% blocking，而 autocompact 在 effective−13k ≈ 93%，正好夹在中间会抢跑。

`autoCompactIfNeeded`（`autoCompact.ts:241`）的顺序：
1. 熔断器：连续失败 ≥3 次直接不试了（`autoCompact.ts:260-265`）
2. `shouldAutoCompact` 检查
3. **先试 session memory 压缩**（`trySessionMemoryCompaction`，`autoCompact.ts:288`）
4. 再走 `compactConversation`（`autoCompact.ts:313`）
5. 成功 → `setLastSummarizedMessageId(undefined)` + `runPostCompactCleanup(querySource)` + 失败计数归零
6. 失败 → 失败计数 +1，回传给 query loop 存进 `state.autoCompactTracking`

### 5.3 Microcompact — 只清 tool_result，保 prompt cache

**文件：`src/services/compact/microCompact.ts`（530 行）**

只针对这 8 个工具的结果（`microCompact.ts:41-50`）：
```ts
const COMPACTABLE_TOOLS = new Set<string>([
  FILE_READ_TOOL_NAME,
  ...SHELL_TOOL_NAMES,
  GREP_TOOL_NAME,
  GLOB_TOOL_NAME,
  WEB_SEARCH_TOOL_NAME,
  WEB_FETCH_TOOL_NAME,
  FILE_EDIT_TOOL_NAME,
  FILE_WRITE_TOOL_NAME,
])
```
清空后的占位符：
```ts
// src/services/compact/microCompact.ts:36
export const TIME_BASED_MC_CLEARED_MESSAGE = '[Old tool result content cleared]'
```

`microcompactMessages()`（`microCompact.ts:253`）有**三条路**，按优先级：
1. **time-based**（`maybeTimeBasedMicrocompact` @446 / `evaluateTimeBasedTrigger` @422）：如果距离**上一条 assistant 消息的时间间隔**超过阈值，说明服务端 cache 已经过期，整个前缀反正要重写 —— 那就**趁重写之前把老 tool_result 就地清空**。配置在 `timeBasedMCConfig.ts:32-36`（GrowthBook `tengu_slate_heron`）：
   ```ts
   const TIME_BASED_MC_CONFIG_DEFAULTS: TimeBasedMCConfig = {
     enabled: false,
     gapThresholdMinutes: 60,   // 服务端 cache TTL 是 1h，60min 是安全值
     keepRecent: 5,             // 保留最近 5 个可压缩 tool result
   }
   ```
   `keepRecent` 有个 floor-at-1 的保护（`microCompact.ts:458-461`），注释：*"slice(-0) returns the full array (paradoxically keeps everything)"*。
2. **cached microcompact**（`cachedMicrocompactPath` @305，`feature('CACHED_MICROCOMPACT')`）：**不改本地消息内容**，而是往 API 请求里塞 `cache_edits` 块，让服务端在**不失效缓存前缀**的前提下删掉旧 tool_result。这是 microcompact 的当前主力路径。触发/保留阈值来自 GrowthBook（`config.triggerThreshold` / `config.keepRecent`）。`cache_edits` 块会被 pin 在固定的 user 消息位置反复重发（`addCacheBreakpoints` 里的 `pinnedEdits` 逻辑，`claude.ts:3127-3162`）。
3. **legacy 路径已删除**：
   ```ts
   // src/services/compact/microCompact.ts:288-292
   // Legacy microcompact path removed — tengu_cache_plum_violet is always true.
   // For contexts where cached microcompact is not available (external builds,
   // non-ant users, unsupported models, sub-agents), no compaction happens here;
   // autocompact handles context pressure instead.
   return { messages }
   ```
   **这一条对外部构建极其重要：普通用户根本没有 microcompact**，`deps.microcompact` 在外部构建里基本是 identity 函数，全靠 autocompact 兜底。

图片/文档在估算里统一按 **2000 token** 算（`IMAGE_MAX_TOKEN_SIZE = 2000`，`microCompact.ts:38`）。

### 5.4 `compactConversation` — 真正的 LLM 摘要

**文件：`src/services/compact/compact.ts`（1,705 行）**，入口 `compactConversation()` @ **387**。

常量：
```ts
// src/services/compact/compact.ts:122-131
export const POST_COMPACT_MAX_FILES_TO_RESTORE = 5
export const POST_COMPACT_TOKEN_BUDGET = 50_000
export const POST_COMPACT_MAX_TOKENS_PER_FILE = 5_000
export const POST_COMPACT_MAX_TOKENS_PER_SKILL = 5_000
export const POST_COMPACT_SKILLS_TOKEN_BUDGET = 25_000
const MAX_COMPACT_STREAMING_RETRIES = 2
// :227
const MAX_PTL_RETRIES = 3
const PTL_RETRY_MARKER = '[earlier conversation truncated for compaction retry]'
```

**流程（`compact.ts:396-748`）：**
1. `preCompactTokenCount = tokenCountWithEstimation(messages)`
2. 跑 **PreCompact hook**（`executePreCompactHooks`，`compact.ts:413`），hook 可以注入 `customInstructions`
3. 用 **forked agent** 调模型做摘要（`streamCompactSummary` → `runForkedAgent` → `queryModelWithStreaming`）。fork 会**共享主对话的 prompt cache 前缀**（GrowthBook `tengu_compact_cache_prefix`，默认 true，`compact.ts:435-438`，注释里说 false 路径 98% cache miss，占全舰队 cache_creation 的 0.76% ≈ 380 亿 token/天）
4. **压缩请求本身 prompt-too-long 的自救**（CC-1180）：`truncateHeadForPTLRetry`（`compact.ts:243`）—— 按 API round 分组（`groupMessagesByApiRound`，`src/services/compact/grouping.ts:22`），从头丢弃最老的组直到覆盖 token gap；解析不出 gap 就丢 20% 的组；丢完必须留至少 1 组；如果丢到第一条是 assistant，前面补一条合成的 user marker（API 要求首条必须是 user）。最多重试 3 次。
5. 摘要拿到后：
   ```ts
   // src/services/compact/compact.ts:517-522
       // Store the current file state before clearing
       const preCompactReadFileState = cacheToObject(context.readFileState)
       // Clear the cache
       context.readFileState.clear()
       context.loadedNestedMemoryPaths?.clear()
   ```
6. **重放上下文**（这是压缩后"恢复 working context"的关键）：
   - `createPostCompactFileAttachments`（`compact.ts:1415`）：按 `readFileState` 的 timestamp 倒序取**最近 5 个文件**，每个最多 **5,000 token**，总共不超过 **50,000 token**
   - plan 文件（`createPlanAttachmentIfNeeded` @1470）
   - plan mode 指令（如果当前在 plan mode）
   - 已调用的 skill 内容（每个 5k，总共 25k）
   - **重新宣告** deferred tools / agent listing / MCP instructions（因为 delta attachment 被压缩吃掉了，`compact.ts:563-585`，用空 messages 数组 diff → 宣告全集）
7. 跑 **SessionStart hook**（`trigger: 'compact'`，`compact.ts:592`）
8. 造 boundary marker（`createCompactBoundaryMessage`，`compact.ts:598`），把 `preCompactDiscoveredTools` 挂上去（`compact.ts:606-611`）
9. 造 summary user 消息（`isCompactSummary: true, isVisibleInTranscriptOnly: true`，`compact.ts:614-624`）
10. 跑 **PostCompact hook**（`compact.ts:723`）
11. `notifyCompaction()` 重置 cache-break 检测基线 + `markPostCompaction()` + `reAppendSessionMetadata()`（把会话标题/tag 重新追加到文件尾部 16KB 窗口内，否则 `--resume` 列表会显示自动生成的标题，`compact.ts:706-711`）

**摘要 prompt**（`src/services/compact/prompt.ts`）：九段式（不是八段）：
1. Primary Request and Intent
2. Key Technical Concepts
3. Files and Code Sections
4. Errors and fixes
5. Problem Solving
6. **All user messages**（"List ALL user messages that are not tool results"）
7. Pending Tasks
8. Current Work
9. Optional Next Step（要求 **verbatim 引用**："include direct quotes from the most recent conversation showing exactly what task you were working on and where you left off. This should be verbatim to ensure there's no drift in task interpretation."）

模型要先写 `<analysis>` 再写 `<summary>`，`<analysis>` 是草稿本，`formatCompactSummary()`（`prompt.ts:311`）会**把它整段扔掉**。

prompt 头尾各夹一段"不许调工具"（`NO_TOOLS_PREAMBLE` @19、`NO_TOOLS_TRAILER` @269），注释解释原因（`prompt.ts:12-18`）：fork 继承了父对话全部工具（cache key 必须匹配），Sonnet 4.6+ 的 adaptive thinking 会试图调工具，`maxTurns: 1` 下调工具被拒 = 零输出 = 掉进 streaming fallback（4.6 上 2.79% vs 4.5 上 0.01%）。

摘要注入给模型时的措辞（`prompt.ts:337-374` `getCompactUserSummaryMessage`）：
> `This session is being continued from a previous conversation that ran out of context. The summary below covers the earlier portion of the conversation.`
> …
> `If you need specific details from before compaction (like exact code snippets, error messages, or content you generated), read the full transcript at: <transcriptPath>`

**注意这最后一句**——它把 JSONL transcript 路径直接告诉模型，让模型可以用 Read 工具"翻旧账"。这是把 durable state 当作可寻址外部记忆用的典型手法。

autocompact 时 `suppressFollowUpQuestions = true`，会追加：
> `Continue the conversation from where it left off without asking the user any further questions. Resume directly — do not acknowledge the summary, do not recap what was happening, do not preface with "I'll continue" or similar. Pick up the last task as if the break never happened.`

### 5.5 partial compact + reactive compact + session memory compact

- **`partialCompactConversation`**（`compact.ts:772`）：围绕某个 pivot index 做部分压缩。`direction: 'from'` = 摘要 pivot 之后、保留之前（**prompt cache 保住**）；`direction: 'up_to'` = 摘要 pivot 之前、保留之后（**cache 必然失效**，因为 summary 排在前面）。
- **reactive compact**（`feature('REACTIVE_COMPACT')`）：**被动触发**——不预测，等 API 真的返回 413 prompt_too_long。query.ts 在流式阶段**扣住**（withhold）这个错误消息不 yield（`query.ts:811`），然后在 `query.ts:1119-1166` 调 `reactiveCompact.tryReactiveCompact(...)`，成功就 `continue` 重跑本轮。媒体尺寸错误（image/PDF too large）走同一条路（`isWithheldMediaSizeError`）。`hasAttemptedReactiveCompact` 保证一轮只试一次，防死循环。
- **session memory compact**（`sessionMemoryCompact.ts`，630 行）：用一个持续维护的 "session memory" 文件当摘要，只保留 `lastSummarizedMessageId` 之后的消息（`calculateMessagesToKeepIndex` 会扩到最小值并避免切断 tool_use/tool_result 对）。它**不调压缩 API**，所以 `postCompactTokenCount === truePostCompactTokenCount`（`sessionMemoryCompact.ts:498-501`）。

### 5.6 压缩之后的缓存清理

`src/services/compact/postCompactCleanup.ts` — `runPostCompactCleanup(querySource)`：
- `resetMicrocompactState()`
- `getUserContext.cache.clear?.()` + `resetGetMemoryFilesCache('compact')`（**只有主线程 compact 才清**，注释解释子代理和主线程共享 module-level state，子代理压缩清了会污染主线程）
- `clearSystemPromptSections()` / `clearClassifierApprovals()` / `clearSpeculativeChecks()` / `clearBetaTracingState()` / `clearSessionMessagesCache()`
- **明确不清** `sentSkillNames`：
  > `Intentionally NOT calling resetSentSkillNames(): re-injecting the full skill_listing (~4K tokens) post-compact is pure cache_creation.`

### 5.7 模型可见的压缩预警

`getCompactionReminderAttachment`（`src/utils/attachments.ts:3931`）：GrowthBook `tengu_marble_fox` + **只对 ≥1M 窗口的模型** + 用量超过 effective window 的 **25%** 时，注入一条 `compaction_reminder` attachment 告诉模型"你快被压缩了"。

`getContextEfficiencyAttachment`（`attachments.ts:3963`，HISTORY_SNIP）：每增长 ~10k token 没 snip 就 nudge 一次，鼓励模型主动用 SnipTool 删历史。

---

## 6. 会话持久化：JSONL + parentUuid 单亲链表

**不是事件日志，不是快照，是 append-only 的消息链表。**

### 6.1 路径

```ts
// src/utils/sessionStorage.ts:198
export function getProjectsDir(): string {
  return join(getClaudeConfigHomeDir(), 'projects')   // ~/.claude/projects
}

// src/utils/sessionStorage.ts:202
export function getTranscriptPath(): string {
  const projectDir = getSessionProjectDir() ?? getProjectDir(getOriginalCwd())
  return join(projectDir, `${getSessionId()}.jsonl`)
}

// src/utils/sessionStorage.ts:436
export const getProjectDir = memoize((projectDir: string): string => {
  return join(getProjectsDir(), sanitizePath(projectDir))
})
```
→ `~/.claude/projects/<sanitized-cwd>/<sessionId>.jsonl`
子代理：`~/.claude/projects/<slug>/agent-<agentId>.jsonl`（`sessionStorage.ts:247`，可加子目录 `subagents/workflows/<runId>/`）
子代理元数据：`.meta.json` 旁路文件（`writeAgentMetadata` @283 / `readAgentMetadata` @292）
大 tool result：`~/.claude/projects/<slug>/<sessionId>/tool-results/<id>.{txt,json}`

`MAX_TRANSCRIPT_READ_BYTES = 50 * 1024 * 1024`（`sessionStorage.ts:229`），注释：*"session JSONL can grow to multiple GB (inc-3930)"*。

### 6.2 写入：批量、异步、per-file 队列

`class Project`（`sessionStorage.ts:532`）是单例写入器：
```ts
// src/utils/sessionStorage.ts:565-568
  private flushTimer: ReturnType<typeof setTimeout> | null = null
  private activeDrain: Promise<void> | null = null
  private FLUSH_INTERVAL_MS = 100                      // 远程模式降到 10ms
  private readonly MAX_CHUNK_BYTES = 100 * 1024 * 1024
```
- `enqueueWrite(filePath, entry)`（@606）：push 到 per-file 队列，`scheduleDrain()`
- `drainWriteQueue()`（@645）：把队列 splice 空，拼成一个大字符串，`fsAppendFile(filePath, content, { mode: 0o600 })`。目录不存在就 `mkdir(recursive, mode 0o700)` 重试。
- **懒物化**：`materializeSessionFile()`（@976）—— session 文件**只在第一条 user/assistant 消息时才创建**（`insertMessageChain` @1005-1010）。在那之前的 hook/attachment 消息缓存在 `pendingEntries`。避免产生"只有元数据"的空会话文件。
- `shouldSkipPersistence()`（@960）：test 环境 / `cleanupPeriodDays === 0` / `--no-session-persistence` / `CLAUDE_CODE_SKIP_PROMPT_HISTORY` → 完全不落盘。

### 6.3 落盘的 entry 结构

```ts
// src/utils/sessionStorage.ts:1039-1064
        const transcriptMessage: TranscriptMessage = {
          parentUuid: isCompactBoundary ? null : effectiveParentUuid,
          logicalParentUuid: isCompactBoundary ? parentUuid : undefined,
          isSidechain,
          teamName: teamInfo?.teamName,
          agentName: teamInfo?.agentName,
          promptId: message.type === 'user' ? (getPromptId() ?? undefined) : undefined,
          agentId,
          ...message,
          // Session-stamp fields MUST come after the spread. On --fork-session
          // and --resume, messages arrive as SerializedMessage (carries source
          // sessionId/cwd/etc. ...
          userType: getUserType(),
          entrypoint: getEntrypoint(),
          cwd: getCwd(),
          sessionId,
          version: VERSION,
          gitBranch,
          slug,
        }
        await this.appendEntry(transcriptMessage)
        if (isChainParticipant(message)) {
          parentUuid = message.uuid
        }
```

**几个关键设计：**
- **compact boundary 的 `parentUuid = null`**（切断链条！），真正的父存在 `logicalParentUuid` 里。这就是"压缩即截断"在磁盘上的表示。
- tool_result user 消息的 `parentUuid` 会被覆写成 `sourceToolAssistantUUID`（@1031-1037），指向**发起这个 tool_use 的那条 assistant**，而不是线性前驱。这让磁盘拓扑从链表变成了 **DAG**。
- 每条消息都带 `gitBranch` / `cwd` / `version` / `sessionId` / `slug`。

### 6.4 REPL → 磁盘的桥：`useLogMessages`

`src/hooks/useLogMessages.ts:19` 是唯一的写入触发点（交互模式）。它维护三个 ref：
- `lastRecordedLengthRef` —— 增量写的游标（messages 在两次压缩之间是 append-only）
- `firstMessageUuidRef` —— **首条 uuid 变了 = 压缩或 /clear 重建了数组** → 全量重写
- `callSeqRef` —— 防止异步 `.then()` 用旧结果覆盖新状态

注释里三种情况分得很清：`isIncremental`（同头、变长）、`isSameHeadShrink`（同头、变短 = tombstone / rewind / snip / partial compact）、压缩（换头）。

---

## 7. Resume / Fork / 崩溃恢复

### 7.1 加载：从叶子回溯到根

```ts
// src/utils/sessionStorage.ts:2294 loadTranscriptFromFile
    // Find the most recent leaf message using pre-computed leaf UUIDs
    const leafMessage = findLatestMessage(messages.values(), msg =>
      leafUuids.has(msg.uuid),
    )
    if (!leafMessage) {
      throw new Error('No valid conversation chain found in JSONL file')
    }
    // Build the conversation chain backwards from leaf to root
    const transcript = buildConversationChain(messages, leafMessage)
```

```ts
// src/utils/sessionStorage.ts:2069
export function buildConversationChain(
  messages: Map<UUID, TranscriptMessage>,
  leafMessage: TranscriptMessage,
): TranscriptMessage[] {
  const transcript: TranscriptMessage[] = []
  const seen = new Set<UUID>()
  let currentMsg: TranscriptMessage | undefined = leafMessage
  while (currentMsg) {
    if (seen.has(currentMsg.uuid)) {
      logError(new Error(`Cycle detected in parentUuid chain at message ${currentMsg.uuid}. Returning partial transcript.`))
      logEvent('tengu_chain_parent_cycle', {})
      break
    }
    seen.add(currentMsg.uuid)
    transcript.push(currentMsg)
    currentMsg = currentMsg.parentUuid
      ? messages.get(currentMsg.parentUuid)
      : undefined
  }
  transcript.reverse()
  return recoverOrphanedParallelToolResults(messages, transcript, seen)
}
```

**因为 append-only + 单亲指针，一个 JSONL 文件里其实存在多条分支**（用户 esc-esc 回退再重问就分叉了）。加载时选"时间戳最新的叶子"那条链——这就是 `--resume` 的语义。

`recoverOrphanedParallelToolResults`（@2118）是补丁：单亲 walk 会漏掉并行 tool_use 产生的 sibling assistant 和它们的 tool_result（磁盘拓扑是 DAG，walk 是 linked-list）。这个后处理按 `message.id` 分组把丢掉的 sibling + tool_result 补回去，并 splice 到正确位置保持连续。

加载时的三个 in-place 变换（都在 `loadTranscriptFile` 里）：
- `applyPreservedSegmentRelinks`（@1839）：压缩时 `messagesToKeep` 在磁盘上还是**旧的 parentUuid**（dedup 跳过，改不了），加载时要把 head→anchor、anchor 的其他孩子→tail 重新接线；然后**删掉最后一个 boundary 之前所有非保留消息**。还有一个精妙的修复（@1920-1939）：**把保留消息的 `usage` 全部清零**，否则磁盘上的 `input_tokens`（反映压缩前的 190K）会让 resume 后立刻触发 autocompact 死循环。
- `applySnipRemovals`（@1982）：snip 删掉的消息在磁盘上还在，靠 boundary 里记录的 `removedUuids` 重放删除，并把跨 gap 的 parentUuid 重新接线。注释里有实测数据：*"resume immediately PTLs (adamr-20260320-165831: 397K displayed → 1.65M actual)"*。
- `progressBridge`：老 transcript 里 progress 消息在链上，加载时要跨过去。

### 7.2 `--resume` vs `--fork-session`

`processResumedConversation`（`src/utils/sessionRestore.ts:409`）：
```ts
// src/utils/sessionRestore.ts:435-463
  // Reuse the resumed session's ID unless --fork-session is specified
  if (!opts.forkSession) {
    const sid = opts.sessionIdOverride ?? result.sessionId
    if (sid) {
      switchSession(asSessionId(sid), opts.transcriptPath ? dirname(opts.transcriptPath) : null)
      await renameRecordingForSession()
      await resetSessionFilePointer()
      restoreCostStateForSession(sid)
    }
  } else if (result.contentReplacements?.length) {
    // --fork-session keeps the fresh startup session ID. ...
    await recordContentReplacement(result.contentReplacements)
  }
```

- **`--resume` / `--continue`**：复用原 sessionId，`adoptResumedSessionFile()`（@487）把 sessionFile 指针指回原 JSONL，**继续 append**。恢复：worktree cwd、session metadata（标题/tag/PR）、agent 定义 + model override、coordinator mode、file history、attribution、context-collapse commit log、todos。
- **`--fork-session`**：**保留全新的 startup sessionId**，`removeExtraFields`（`sessionStorage.ts:1814`，只剥 `isSidechain` 和 `parentUuid`）后，`useLogMessages` 在 REPL mount 时把所有源消息**重新写一遍**到新 JSONL（新的 parentUuid 链）。fork **不接管原会话的 worktree**（`sessionRestore.ts:470-472`），但要**手动把 contentReplacement 记录种进新文件**，否则 fork 后的会话会把已替换的 tool result 判定为 FROZEN → 发全文 → 永久 cache miss。
- **`--session-id` 只能配 `--fork-session` 用**（`src/main.tsx:1285-1288`）。

### 7.3 崩溃恢复

`src/utils/conversationRecovery.ts`（597 行）：
- `deserializeMessagesWithInterruptDetection`（@164）—— 加载时检测**未完成的 tool_use**（进程崩在工具执行中间），补一条合成 tool_result
- `filterUnresolvedToolUses`（`messages.ts:2795`）—— 剔掉配不上 result 的 tool_use
- `restoreSkillStateFromMessages`（@382）—— 从历史恢复"已注入过哪些 skill"
- `checkResumeConsistency`（`sessionStorage.ts:2224`）

worktree 崩溃恢复（`sessionRestore.ts:332` `restoreWorktreeForResume`）用 `process.chdir` 当 TOCTOU-safe 的存在性检查——目录没了就写 `saveWorktreeState(null)` 标记"已退出"。

API 层还有 `ensureToolResultPairing`（`claude.ts:1301`）作为最后一道防线：**给孤儿 tool_use 插合成 error result，剥掉孤儿 tool_result**。注释明说是为了 remote/teleport 会话恢复。

---

## 8. 历史裁剪总表

| 机制 | 触发 | 粒度 | 是否调 LLM | 是否影响 prompt cache | 代码 |
|---|---|---|---|---|---|
| compact boundary 切片 | 每次 iteration | 丢弃 boundary 之前全部 | 否 | — | `messages.ts:4643` |
| tool_result 落盘预算 | 单条 user 消息 >200K chars | 该消息内最大的 FRESH 结果 | 否 | 冻结机制保证不炸 | `toolResultStorage.ts:769` |
| 单 tool_result 落盘 | >50K chars（或工具自定义） | 单个结果 → preview + 文件路径 | 否 | 同上 | `toolResultStorage.ts:55` |
| snip（ant-only） | 模型主动调 SnipTool | 中段消息范围 | 否（模型决策） | 会炸 | `snipCompact.ts`(stub) |
| time-based microcompact | 距上条 assistant >60min | 清空老 tool_result 内容 | 否 | cache 反正冷了 | `microCompact.ts:446` |
| cached microcompact（ant-only） | 老 tool_result 数量超阈值 | 服务端 `cache_edits` 删除 | 否 | **不炸**（设计目的） | `microCompact.ts:305` |
| context collapse（ant-only） | 90% commit / 95% blocking | 区间折叠成 summary | 是 | 部分 | `contextCollapse/`(stub) |
| session memory compact | autocompact 前先试 | 保留 lastSummarized 之后 | 否（memory 已在别处生成） | 会炸 | `sessionMemoryCompact.ts:514` |
| **autocompact** | tokens ≥ effective−13K | 全历史 → 九段摘要 | **是** | 会炸（有 fork cache 共享缓解） | `autoCompact.ts:241` |
| reactive compact（ant-only） | API 返回 413 | 同 autocompact | 是 | 会炸 | `reactiveCompact.ts`(stub) |
| PTL retry head-truncate | 压缩请求本身 413 | 丢最老的 API round 组 | 否 | 会炸 | `compact.ts:243` |
| blocking limit 预检 | tokens ≥ effective−3K 且 autocompact 关 | 直接拒绝这一轮 | 否 | — | `query.ts:637-647` |
| media strip | >100 媒体项 | 丢最老的媒体 | 否 | 会炸 | `claude.ts:1312` |
| 错误驱动的 block strip | 收到 PDF/image too large 错误 | 永久剔除那条消息的对应块 | 否 | 会炸一次 | `messages.ts:2003-2054` |

---

## 9. ⚠️ 重要发现：一半的压缩策略在这个还原树里是**空壳**

`src/services/compact/` 里有 5 个文件是**几行的假实现**（因为它们被 `feature()` 门控，在发布的 npm 包里被 bun 的 DCE 完全消除了，sourcemap 里就没有它们的 `sourcesContent`，还原者只能写 stub 让 import 不报错）：

```ts
// src/services/compact/reactiveCompact.ts —— 全文（91 字节）
export async function runReactiveCompact<T>(messages: T): Promise<T> {
  return messages
}
```
但 `src/query.ts:1120` 调的是 `reactiveCompact.tryReactiveCompact({...})`，`src/commands/compact/compact.ts:87` 调的是 `reactiveCompact.isReactiveOnlyMode()` —— **stub 里根本没有这些导出**。

同样是 stub 的：
- `src/services/compact/snipCompact.ts`（221 字节，只有 `snipCompactIfNeeded` / `isSnipBoundaryMessage`，缺 `isSnipRuntimeEnabled` / `shouldNudgeForSnips`）
- `src/services/compact/snipProjection.ts`（149 字节，导出 `projectSnippedMessages`，但调用方要的是 `projectSnippedView`）
- `src/services/compact/cachedMCConfig.ts`（54 字节，`return null`）
- `src/services/contextCollapse/index.ts`（51 行）/ `operations.ts`（7 行）/ `persist.ts`（1 行）
- **`src/services/compact/cachedMicrocompact.ts` 干脆不存在**（`microCompact.ts:66` `await import('./cachedMicrocompact.js')` 会失败）
- **`src/services/compact/compactMessages.ts` 也不存在**（`compact.ts:242` 的注释引用了它）

**结论：**
1. **外部构建（也就是你 npm 装的 claude-code）里，实际生效的压缩只有两条半**：autocompact（LLM 摘要）+ tool_result 落盘预算 + time-based microcompact（但默认 `enabled: false`）。**cached microcompact、reactive compact、history snip、context collapse 全是 ant-only。**
2. 这些 stub 是理解"哪些代码是给内部用的"的**最强信号**——比 `feature()` 名字本身更硬。
3. 想从这个仓库读 reactive compact / snip 的实现是**读不到的**，只能从调用点和注释反推。

---

## 10. 值得学的设计

1. **压缩不是删除，是插标记 + 切片。** `compact_boundary` 的 `parentUuid = null` 让磁盘上的链天然断开，内存里 `getMessagesAfterCompactBoundary` 天然切片，UI 还能保留 scrollback。一个标记消息解决了三个视图的一致性。
2. **"已发给模型的东西，命运冻结。"** `enforceToolResultBudget` 的 `seenIds` 是整个 prompt-cache 友好设计的缩影：宁可多花 token，也不能在中途改写已缓存的前缀。
3. **压缩后重放 working context，而不是让模型重新探索。** 最近 5 个文件 / 50K token / 每文件 5K，plan、skill、deferred tool 全部重新宣告。摘要里还直接给出 transcript 路径让模型自己去翻。
4. **熔断器 + 观测驱动的常量。** `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3` 的注释直接写了 BigQuery 数字（1,279 个会话 50+ 次连续失败，浪费 25 万 API 调用/天）。`MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000` 来自 p99.99 = 17,387。这些常量全是数据算出来的，不是拍脑袋。
5. **依赖注入让主循环可测。** `deps.microcompact` / `deps.autocompact` / `deps.callModel`（`src/query/deps.ts`），测试里全可替换。
6. **`using pendingMemoryPrefetch`**（`query.ts:301`）—— 用 TC39 explicit resource management 保证 generator 任何退出路径（throw / return / abort）都能 dispose 预取任务。
7. **摘要 prompt 要求 verbatim 引用**。第 9 段明确要求"direct quotes … verbatim to ensure there's no drift in task interpretation"——承认摘要本身是有损的，用逐字引用锚住最关键的一条信息（当前在干什么）。

---

## 11. 这个项目"没做"的事

- **没有 RAG / 向量检索来选历史。** `memdir` 的 `findRelevantMemories` 是唯一的语义检索，而且是给 memory 文件用的，不是给对话历史用的。对话历史的裁剪全是**位置性的**（最近 N 条 / boundary 之后 / 最老的组）+ 一次性 LLM 摘要。
- **没有分层/递归摘要。** 压缩就是一次性把全部历史扔给模型出一份摘要。多次压缩之间是"摘要的摘要"（`isRecompactionInChain` 只是打点，没有特殊处理），信息衰减是承认的现实（所以才给 transcript 路径让模型去翻）。
- **没有结构化的 durable memory 写回。** 摘要是一段纯文本 user 消息，不是 KV / 图 / 数据库。session memory（`sessionMemoryCompact`）是唯一的例外，但它是 EXPERIMENT。
- **没有 token 精确计数。** 全靠 `tokenCountWithEstimation`（上次 API usage + 之后消息的 char/4 粗估）。没有本地 tokenizer。
- **没有跨会话的上下文继承**（除了 CLAUDE.md / memdir / 手动 resume）。每个 session 是独立的 JSONL。
- **事件溯源做了一半。** JSONL 是 append-only，但**不是事件日志**——它存的是消息快照，不是"发生了什么"的事件。压缩、snip、tombstone 这些"变更"是靠**加载时的 in-place patch**（`applyPreservedSegmentRelinks` / `applySnipRemovals`）而不是重放事件实现的。这导致 `sessionStorage.ts` 有 5,105 行，其中相当一部分是在修补这个抽象漏洞（"消息删了但磁盘上还在，加载时要重新接线"）。这是**整个设计里最重的技术债**。
