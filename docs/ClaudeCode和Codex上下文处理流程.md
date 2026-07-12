> From: https://chatgpt.com/c/6a5214d6-e92c-83ea-b228-d0523fd76319

# you asked

message time: 2026-07-11 18:03:01

WTFisHarness
九大组件
专项深挖
关系图
ClaudeCode
Codex
专项深挖 / q1 · context-assembly
上下文是怎么塞进 LLM 的？
你带着一个具体问题来：一次真实请求发出去时，system prompt 在哪、项目指令（CLAUDE.md / AGENTS.md）在哪、历史消息怎么排、工具结果以什么 role 回填、图片怎么编码？这一页把两个项目的请求体逐字段拆开，给确切的常量值和源码行号。

核心结论
上下文不是拼成一个大字符串，而是被拆成三类——system prompt、会话消息、工具结果——按两家各自的 API 契约塞进不同字段。决定「谁进 system、谁进 user、能否缓存」的不是设计偏好，而是协议本身：ClaudeCode 走 Anthropic Messages API（system[] + messages[] + tools[]），Codex 走 OpenAI Responses API（instructions(String) + input[] + tools[]）。两者却达成同一个共识：项目指令 CLAUDE.md / AGENTS.md 都不进 system，而是当作 user 消息注入——因为它随仓库变化，放进 system 会天天击穿缓存。
一次请求 = 三块
先看顶层骨架。两个项目发出的请求体都可以归约成同样的三块——系统指令、会话历史、工具清单——但装它们的字段名和数据形态完全不同，这个差异会一路传导到后面每一个细节。

ClaudeCode · Anthropic Messages API
system: TextBlockParam[]
messages: MessageParam[]
tools: [ … ]
system = 数组，每块可挂 cache_control
Codex · OpenAI Responses API
instructions: String
input: Vec<ResponseItem>
tools: [ … ]
system = 一整个 instructions 字符串
同样三块，两种装法。彩色块就是 system prompt 的落点——一个是可分块的数组，一个是顶层字符串。
ClaudeCode 怎么塞
请求体在 paramsFromContext 里拼出，返回对象直接对应上面三块：

return {
  model: normalizeModelStringForAPI(options.model),
  messages: addCacheBreakpoints(          // ← 历史消息（含工具结果、图片）
    messagesForAPI, enablePromptCaching, options.querySource, ...,
  ),
  system,                                 // ← system prompt（TextBlockParam[]）
  tools: allTools,                        // ← toolSchemas + extraToolSchemas
  tool_choice: options.toolChoice,
  metadata: getAPIMetadata(),
  max_tokens: maxOutputTokens,
  thinking,
  ...
}
src/services/api/claude.ts:1699-1728
关键一点：system 是一个 TextBlockParam[] 数组，不是一整个字符串——这样才能给不同段落挂不同的 cache_control。这个「数组化」是理解 ClaudeCode 所有复杂度的钥匙。

System prompt：分段数组 + 缓存边界
getSystemPrompt() 返回 Promise<string[]>，每个元素是一「段」。段的顺序是固定的：

return [
  // --- 静态内容（可跨 org 缓存）---
  getSimpleIntroSection(outputStyleConfig),   // "You are an interactive agent..."
  getSimpleSystemSection(),                    // # System
  ...getSimpleDoingTasksSection() ...,         // # Doing tasks
  getActionsSection(),                         // # Executing actions with care
  getUsingYourToolsSection(enabledTools),      // # Using your tools
  getSimpleToneAndStyleSection(),              // # Tone and style
  getOutputEfficiencySection(),                // # Output efficiency
  // === 缓存边界标记 ===
  ...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
  // --- 动态内容（每会话/每轮可变）---
  ...resolvedDynamicSections,   // session_guidance / memory / env_info_simple /
                                // output_style / mcp_instructions / scratchpad / ...
].filter(s => s !== null)
src/constants/prompts.ts:560-576
那条分割线是全场最重要的常量：

SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
src/constants/prompts.ts:114
它把「跨用户可缓存的静态前缀」和「会话相关的动态尾部」切开。源码注释明确警告：改这个 marker 必须同步改 utils/api.ts 的 splitSysPromptPrefix 和 claude.ts 的 buildSystemPromptBlocks。
prompts.ts:105-113

intro 段的原文（system 数组的第一段主体）：

You are an interactive agent that helps users with software engineering tasks. Use the instructions below and the tools available to you to assist the user.

<CYBER_RISK_INSTRUCTION>
IMPORTANT: You must NEVER generate or guess URLs for the user unless you are confident that the URLs are for helping the user with programming. You may use URLs provided by the user in their messages or local files.
src/constants/prompts.ts:179-183
身份前缀：独立的可缓存块
数组交给 API 前，还会在最前面插两块——attribution header 和身份前缀：

systemPrompt = asSystemPrompt([
  getAttributionHeader(fingerprint),   // "x-anthropic-billing-header: cc_version=...; cc_entrypoint=..."
  getCLISyspromptPrefix({ isNonInteractive, hasAppendSystemPrompt }),  // "You are Claude Code, ..."
  ...systemPrompt,
  ...(advisorModel ? [ADVISOR_TOOL_INSTRUCTIONS] : []),
  ...(injectChromeHere ? [CHROME_TOOL_SEARCH_INSTRUCTIONS] : []),
].filter(Boolean))
src/services/api/claude.ts:1358-1369
身份前缀有三种确切取值：

DEFAULT_PREFIX = "You are Claude Code, Anthropic's official CLI for Claude."
AGENT_SDK_PREFIX = "You are a Claude agent, built on Anthropic's Claude Agent SDK."
// 第三种：AGENT_SDK_CLAUDE_CODE_PRESET_PREFIX（非交互 + append prompt）
src/constants/system.ts:10-12
最后 buildSystemPromptBlocks() 把 string[] 变成 TextBlockParam[]：attribution header 单独成块（cacheScope: null，不缓存），CLI 前缀成块（cacheScope: 'org'），其余 join 成块（cacheScope: 'org'）。
claude.ts:3213-3237 · utils/api.ts:411-434

env 进 system，git status 追加到 system 尾部
computeSimpleEnvInfo() 生成 # Environment 段（cwd / 是否 git 仓库 / Platform / Shell / OS Version / 模型说明 + 知识截止日期），作为 env_info_simple 动态段进 system 数组。
prompts.ts:651-710

git status 走另一条路：它被追加到 system prompt 的最末尾，而不是放进 user 消息：

export function appendSystemContext(systemPrompt, context) {
  return [
    ...systemPrompt,
    Object.entries(context).map(([key, value]) => `${key}: ${value}`).join('\n'),
  ].filter(Boolean)
}
src/utils/api.ts:437-447 · 调用点 query.ts:449-451
git status 文本形如「This is the git status at the start of the conversation…」，含 branch / main branch / git user / status / recent commits，其中 git status --short 有截断上限 MAX_STATUS_CHARS = 2000。
src/context.ts:20 / 96-103

CLAUDE.md：注入成「第一条 user 消息」
这是最容易猜错的一点——CLAUDE.md 不在 system prompt 里。它由 getUserContext() 组装，再通过 prependUserContext() 塞成整个会话的第一条 user 消息，用 <system-reminder> 包裹、标记 isMeta: true：

return [
  createUserMessage({
    content: `<system-reminder>
As you answer the user's questions, you can use the following context:
${Object.entries(context).map(([key, value]) => `# ${key}\n${value}`).join('\n')}

      IMPORTANT: this context may or may not be relevant to your tasks. You should not respond to this context unless it is highly relevant to your task.
</system-reminder>`,
    isMeta: true,
  }),
  ...messages,
]
src/utils/api.ts:449-474 · 调用点 query.ts:660
实证。本页由一个 agent 生成，它自己收到的上下文正是这个格式——开头一段 <system-reminder>\nAs you answer the user's questions…\n# userEmail … # currentDate …。真实运行时 CLAUDE.md 会以 # claudeMd 段出现在同一块里。用 isMeta + <system-reminder> 而不是 system，是为了不污染可跨用户缓存的 system 前缀。
下图把 ClaudeCode 的六类上下文各自的落点画出来——注意四类静态/半静态内容全都汇入可缓存的 system[]，而项目指令和工具结果被刻意隔离到 user 消息里：

身份前缀 (system.ts)
# System / # Tools 等静态段
# Environment (cwd)
git status（尾部追加）
CLAUDE.md / memory
工具结果 + 图片
system: TextBlockParam[]
静态前缀可跨 org 缓存
第一条 user 消息 · isMeta
user 消息 · tool_result block
ClaudeCode 的六类上下文落点：四类汇入可缓存 system[]，项目指令与工具结果隔离进 user 消息。
工具结果：以 role='user' 回填
工具执行完，结果作为一条 role:'user' 消息返回，里面是 type:'tool_result' 的 content block，靠 tool_use_id 和 assistant 发出的 tool_use 配对：

message: createUserMessage({
  content: [{
    type: 'tool_result',
    content: `<tool_use_error>...</tool_use_error>`,   // 或正常结果
    is_error: true,                                    // 出错时
    tool_use_id: toolUse.id,                            // 配对 assistant 的 tool_use
  }],
  sourceToolAssistantUUID: assistantMessage.uuid,
})
src/services/tools/toolExecution.ts:397-408 · utils/messages.ts:626-629
缓存断点也在这条链路上：addCacheBreakpoints() 插入恰好一个 message 级 cache_control marker——普通请求打在最后一条消息，fire-and-forget fork（skipCacheWrite）打在倒数第二条：

// Exactly one message-level cache_control marker per request.
const markerIndex = skipCacheWrite ? messages.length - 2 : messages.length - 1
src/services/api/claude.ts:3078-3089
图片 / 文件：base64 source block
图片返回 Anthropic 标准图片块，数据是内联 base64：

{
  type: 'image',
  source: {
    type: 'base64',
    media_type: `image/${mediaType}`,   // e.g. image/png
    data: buffer.toString('base64'),
  },
}
src/tools/FileReadTool/FileReadTool.ts:660-664 / 928-933
PDF 走 document 块（media_type:'application/pdf'）。这些块可以内嵌在 tool_result（user 消息）里，也可以直接进 user 消息。
FileReadTool.ts:1006-1008





-------


我想问一下，对ClaudeCode进行多轮的交互的时候，调用API之前，请求体信息是如何构建的呢？
要上网查一下，然后再回答我的问题，多查查

---

# chatgpt response

我先核对当前公开源码与官方文档，重点确认多轮消息如何累积、何时裁剪/压缩、system 与 user context 的注入顺序，以及工具结果如何回填。

目前确认到一个重要变化：你贴的分析大体方向正确，但对应的是某个源码快照；较新的实现已增加消息配对修复、媒体上限、动态工具加载和 API 侧 context management。下面继续把“第 N 轮请求”完整还原。

## 结论

Claude Code 的多轮对话并不是服务端保存一个 `conversation_id`，然后客户端只发增量。对 Anthropic Messages API 而言，请求基本是无状态的：**Claude Code 在本地维护会话状态，每次调用 API 前重新构造“当前仍需保留的完整上下文”并再次发送**。工具执行环境、文件变化和终端状态也由 Claude Code 本地维护，再转换为消息回填。([Claude Platform Docs](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/bash-tool))

不过要先说明证据边界：Anthropic 明确表示 Claude Code 的内部 system prompt 不公开。下面关于 CLAUDE.md、工具调用和缓存协议的部分有官方文档支撑；涉及 `query.ts`、`claude.ts` 函数级流程的细节，则来自公开流传的**非官方源码快照**，可用于理解架构，但不能视为稳定的官方接口。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/settings))

---

## 一次调用前，整体经过这条流水线

```text
本地会话 transcript
        │
        ▼
取出最近一次 compact 之后的消息
        │
        ▼
裁剪超大工具结果 / snip / microcompact / context collapse
        │
        ▼
必要时 auto-compact：旧历史 → 摘要
        │
        ▼
构造 system prompt + 动态 system context
        │
        ▼
把 CLAUDE.md / memory 作为 meta user message 放到前面
        │
        ▼
把内部消息正规化成 Anthropic messages
        │
        ├─ assistant text
        ├─ assistant tool_use
        ├─ user tool_result
        ├─ image/document blocks
        └─ 普通 user 消息
        │
        ▼
修复 tool_use/tool_result 配对，限制媒体数量
        │
        ▼
构造 tools schema + cache_control
        │
        ▼
anthropic.beta.messages.create({ ...params, stream: true })
```

在较新的源码快照里，真正调用模型前，会先取 `getMessagesAfterCompactBoundary(messages)`，然后依次做工具结果预算控制、history snip、microcompact、context collapse，最后检查是否需要 auto-compact。compact 成功后，原历史会被 `postCompactMessages` 替换，再进入本次 API 调用。([GitHub](https://raw.githubusercontent.com/alex000kim/claude-code/main/src/query.ts))

官方文档也确认 Claude Code 会在接近上下文上限时自动压缩会话，把历史总结成更短的上下文；用户也可以用 `/compact` 主动触发。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/costs))

---

## 第 N 轮请求体大致是什么样

下面是把内部实现简化后的结构，不代表每个版本、模型和云厂商都会带齐所有可选字段：

```json
{
  "model": "claude-...",
  "system": [
    {
      "type": "text",
      "text": "attribution / billing header..."
    },
    {
      "type": "text",
      "text": "You are Claude Code, ...",
      "cache_control": {
        "type": "ephemeral"
      }
    },
    {
      "type": "text",
      "text": "静态系统指令、工具使用规则、风格规则...",
      "cache_control": {
        "type": "ephemeral"
      }
    },
    {
      "type": "text",
      "text": "当前环境、cwd、git 信息等动态上下文..."
    }
  ],

  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "CLAUDE.md、auto memory 等项目上下文"
        }
      ]
    },

    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "用户最初的问题"
        }
      ]
    },

    {
      "role": "assistant",
      "content": [
        {
          "type": "text",
          "text": "我先读取相关文件。"
        },
        {
          "type": "tool_use",
          "id": "toolu_01",
          "name": "Read",
          "input": {
            "file_path": "src/app.ts"
          }
        }
      ]
    },

    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01",
          "content": "文件内容……"
        }
      ]
    },

    {
      "role": "assistant",
      "content": [
        {
          "type": "tool_use",
          "id": "toolu_02",
          "name": "Edit",
          "input": {
            "file_path": "src/app.ts",
            "old_string": "...",
            "new_string": "..."
          }
        }
      ]
    },

    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_02",
          "content": "File updated successfully"
        }
      ]
    }
  ],

  "tools": [
    {
      "name": "Read",
      "description": "...",
      "input_schema": {}
    },
    {
      "name": "Edit",
      "description": "...",
      "input_schema": {}
    }
  ],

  "tool_choice": {
    "type": "auto"
  },
  "max_tokens": 16000,
  "thinking": {
    "type": "adaptive"
  },
  "metadata": {},
  "stream": true
}
```

源码快照中的 `paramsFromContext()` 最后确实组装了 `model`、`messages`、`system`、`tools`、`tool_choice`、`metadata`、`max_tokens`、`thinking`，并视情况添加 `betas`、`temperature`、`context_management`、`output_config` 和 `speed`。随后通过流式 Messages API 发出。([GitHub](https://raw.githubusercontent.com/alex000kim/claude-code/main/src/services/api/claude.ts))

---

## 多轮有两种“轮”

### 1. 用户与 Claude 之间的大轮次

例如：

```text
User 1
Assistant 1
User 2
Assistant 2
User 3
```

当用户输入 `User 3` 时，请求通常不是只发送 `User 3`，而是重新发送：

```text
system
+ CLAUDE.md / memory
+ User 1
+ Assistant 1
+ User 2
+ Assistant 2
+ User 3
```

若历史过长，则会变成：

```text
system
+ CLAUDE.md / memory
+ compact summary
+ compact 后保留的近期消息
+ User 3
```

因此，Claude 所谓的“记得上一轮”，实质是客户端把前面的消息或它们的摘要再次放进请求。

### 2. 一次用户请求内部的 agent/tool 小轮次

用户只问一次：

> 修复这个登录问题并运行测试。

Claude Code 内部可能实际调用 API 五六次：

```text
API #1:
User request
→ Assistant: tool_use(Read)

API #2:
User request
Assistant tool_use(Read)
User tool_result(Read)
→ Assistant: tool_use(Grep)

API #3:
前面的全部内容
User tool_result(Grep)
→ Assistant: tool_use(Edit)

API #4:
前面的全部内容
User tool_result(Edit)
→ Assistant: tool_use(Bash)

API #5:
前面的全部内容
User tool_result(Bash)
→ Assistant: 最终自然语言回答
```

每次收到 `tool_use` 后，Claude Code 在本地执行工具，再把结果放进一条新的 `role: "user"` 消息，内容类型为 `tool_result`，通过 `tool_use_id` 与此前 assistant 的调用配对。官方 API 要求工具结果必须紧跟对应的工具调用，并且在 user 消息内容数组中排在普通文本之前。([Claude Platform](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls))

源码快照中的下一轮状态也非常直接：

```ts
messages: [
  ...messagesForQuery,
  ...assistantMessages,
  ...toolResults,
]
```

也就是“之前保留的历史 + 刚生成的 assistant 消息 + 本地工具执行结果”，然后立即开始下一次 API 调用。([GitHub](https://raw.githubusercontent.com/alex000kim/claude-code/main/src/query.ts))

---

## CLAUDE.md 到底什么时候进去

官方文档现在明确写明：

> CLAUDE.md 的内容以 system prompt 之后的一条 user message 交付，而不是 system prompt 本身。

因此它虽然语义上是“项目指令”，协议层面通常仍是 user 消息。需要真正进入 system 层级的额外指令，应使用 `--append-system-prompt`。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory))

结合源码快照，调用模型时大致是：

```ts
callModel({
  messages: prependUserContext(messagesForQuery, userContext),
  systemPrompt: fullSystemPrompt,
  ...
})
```

也就是说，**每次构造 API 请求时，都会把当前解析出来的 user context 合成一条 meta user 消息，再放到保留会话历史前面**；它并不一定只是首次启动时永久写进 transcript。

另外：

- `CLAUDE.md` 是完整加载的；
- auto memory 的 `MEMORY.md` 默认只加载前 200 行或 25KB；
- `/compact` 后，项目根目录的 CLAUDE.md 会重新从磁盘读取并注入；
- 子目录中的 CLAUDE.md 则通常等再次读取该目录文件时才重新加载。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory))

---

## system prompt 如何构造

从源码快照看，system 并非简单的单个字符串，而是多个文本块：

```text
attribution header
CLI identity prefix
静态 Claude Code 指令
动态环境信息
额外功能指令
```

之后再由 `buildSystemPromptBlocks()` 转成 Anthropic 的 `system: TextBlockParam[]`，并在适当块上设置缓存控制。工具定义则独立放在顶层 `tools[]`，不混入消息历史。([GitHub](https://raw.githubusercontent.com/alex000kim/claude-code/main/src/services/api/claude.ts))

在 API 语义上，缓存的前缀顺序是：

```text
tools → system → messages
```

只要下一次请求的前缀字节保持一致，先前的 system、工具 schema 和旧消息就能从 prompt cache 读取，新增加的 assistant/tool result/user 后缀重新处理。官方缓存文档专门把这种“逐轮增长的消息历史”列为多轮缓存场景。([Claude Platform](https://platform.claude.com/docs/en/build-with-claude/prompt-caching?46f68bc1_page=2&50c59e3f_page=2&f80ce999_page=3))

较新的源码快照仍会给消息历史设置一个 message-level cache marker：普通主调用通常放在最后一条消息；不希望 fork 写入独立尾部缓存时，可能移到倒数第二条。([GitHub](https://raw.githubusercontent.com/alex000kim/claude-code/main/src/services/api/claude.ts))

---

## 调用 API 前还会修正什么

在最终形成 `messages[]` 前，新版源码快照还会做几项防御性处理：

1. 根据当前可用工具，把内部消息正规化成 API 消息。
2. 当会话恢复或远程同步导致配对异常时，补齐孤立 `tool_use` 的错误结果，并移除找不到对应调用的孤立 `tool_result`。
3. 当切换到不支持某些 tool-search 能力的模型时，删除不兼容字段。
4. 删除超过 API 上限的较旧图片或媒体块。
5. MCP 工具默认可延迟加载，不一定把所有 MCP 完整 schema 每次都塞进请求；只发送非延迟工具和已经被发现的工具。([GitHub](https://raw.githubusercontent.com/alex000kim/claude-code/main/src/services/api/claude.ts))

这也是你贴出的旧分析与较新快照相比，变化最明显的地方。

---

## 最准确的一句话模型

可以把 Claude Code 的会话理解成下面这个状态机：

```text
localTranscript
  = compactedHistory
  + humanMessages
  + assistantMessages
  + toolResults
  + attachments

request
  = currentSystemBlocks
  + prependedProjectContext
  + normalize(localTranscript)
  + currentToolSchemas
  + cacheMarkers
```

当模型又输出 `tool_use` 时：

```text
localTranscript += assistantToolUse
executeToolLocally()
localTranscript += userToolResult
重新构造完整 request
再次调用 API
```

当模型不再输出工具调用时，本次用户轮次才真正结束。下一次用户发消息后，Claude Code 再以相同方式，从本地 transcript、当前项目指令、环境状态和工具列表重新构造下一份请求。

---

# you asked

message time: 2026-07-11 18:15:41

上面的是一次用户提了问题，那用户多轮交互呢？信息是如何构建的？依据我刚刚给你贴的WTFisHarness的内容回答
用户的多次prompt是存在哪里呢？使用什么内容来发送每一次的API呢？那随着上下文越来越长，那这个发生API的内容也会越来越长吗（这个不符合网络工程吧，我可以用一个标记加上每一次新产生的内容不就行了，比如是user新的prompt或者是新的tool-use-result之类的内容）？
去看看ClaudeCode是如何处理的？
https://github.com/Rito-w/ClaudeCode/tree/main

---

# chatgpt response

我会把问题拆成三层核对：会话记录存在哪里、每轮 API 实际重发什么、上下文变长后如何靠缓存与压缩控制成本。重点以你给的仓库源码为准。

你问到的关键区别是：

> **Claude Code 在本地以“增量”保存会话，但调用 Anthropic Messages API 时，会重新发送当前有效上下文的完整逻辑内容。**

这里的“完整”不是指从会话开始以来磁盘里的所有原始记录，而是：

```text
当前 system prompt
+ 当前 CLAUDE.md / memory 等 user context
+ 最近一次 compact 之后仍然有效的消息
+ 当前工具定义
```

所以答案是：**随着对话增长，请求体通常会增长；但它会通过 prompt caching、工具结果裁剪和 compact 控制增长。**

---

## 1. 用户多次 prompt 存在哪里

Claude Code 同时维护两份状态。

### 内存中：`messages` 数组

交互式 REPL 里有一个持续存在的 React state：

```ts
const [messages, rawSetMessages] = useState(initialMessages ?? [])
```

用户每提交一次 prompt，就会追加到这个数组：

```ts
setMessages(oldMessages => [
  ...oldMessages,
  ...newMessages,
])

latestMessages = messagesRef.current
```

然后把包含新消息的完整数组交给查询逻辑：

```ts
onQueryImpl(
  latestMessages,
  newMessages,
  ...
)
```

因此，在一次未压缩的多轮会话里，内存大致是：

```text
messages = [
  UserPrompt1,
  AssistantResponse1,

  UserPrompt2,
  AssistantToolUse2,
  UserToolResult2,
  AssistantResponse2,

  UserPrompt3,
  ...
]
```

不是分别保存一个 `userPrompts[]` 和一个 `toolResults[]`，而是保存为一条按时间排序、带 `role` 和内容块类型的消息流。([GitHub](https://github.com/Rito-w/ClaudeCode/raw/refs/heads/main/src/screens/REPL.tsx))

### 磁盘中：会话 JSONL transcript

Claude Code 还会把消息增量写入本地 transcript：

```text
~/.claude/projects/<项目路径编码>/<session-id>.jsonl
```

每行通常是一条消息记录，并带有诸如：

```text
uuid
parentUuid
sessionId
cwd
gitBranch
message
```

等元数据。磁盘写入是增量式的：已经记录过的消息不会反复重写，只把新消息追加到 JSONL。官方文档也说明 Claude Code 会在 `~/.claude/projects/` 下保存本地会话 transcript。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/refs/heads/main/src/utils/sessionStorage.ts))

所以要区分：

```text
本地存储：增量追加
API 调用：重新构造当前有效上下文
```

---

## 2. 用户第二次提问时，API 发送什么

假设第一轮没有工具调用：

```text
U1: 帮我分析这个项目
A1: 项目结构是……
```

用户接着问：

```text
U2: 那数据库层有什么问题？
```

第二轮调用 API 时，不是只发送 `U2`，而是类似：

```json
{
  "system": [
    "Claude Code 身份前缀",
    "静态系统指令",
    "Environment / git 信息"
  ],

  "messages": [
    {
      "role": "user",
      "content": "CLAUDE.md / memory / 项目上下文"
    },
    {
      "role": "user",
      "content": "帮我分析这个项目"
    },
    {
      "role": "assistant",
      "content": "项目结构是……"
    },
    {
      "role": "user",
      "content": "那数据库层有什么问题？"
    }
  ],

  "tools": [
    "Read",
    "Grep",
    "Edit",
    "Bash"
  ]
}
```

结合你贴的 WTFisHarness 内容，可以把第 `n` 次请求表达为：

```text
Request_n =
    currentSystemPrompt
  + prependUserContext(currentUserContext)
  + activeConversationMessages
  + currentToolSchemas
```

其中：

```text
currentUserContext
≈ CLAUDE.md + memory + 其他项目级上下文
```

源码里的主流程确实是先取消息，再进行压缩与裁剪，最后调用：

```ts
messages: prependUserContext(
  messagesForQuery,
  userContext,
)
```

随后经过消息正规化、`tool_use/tool_result` 配对修复、媒体数量限制、缓存断点添加，最终放入请求体的 `messages` 字段。([GitHub](https://github.com/Rito-w/ClaudeCode/raw/refs/heads/main/src/query.ts))

注意：这里的 CLAUDE.md 不是简单地永久写死在 transcript 第一行。每次构造 API 请求时，Claude Code 都可以根据当前 `userContext` 重新把它 prepend 到有效消息前面。这与 WTFisHarness 中“CLAUDE.md 作为第一条 meta user message 注入”的结论一致。

---

## 3. 一次用户 prompt 内部也可能调用很多次 API

用户可能只输入一次：

```text
修复登录问题并运行测试
```

但 Claude Code 内部可能发生：

```text
API 调用 1
U1
→ Assistant: tool_use(Read)

API 调用 2
U1
A: tool_use(Read)
U: tool_result(Read)
→ Assistant: tool_use(Grep)

API 调用 3
U1
A: tool_use(Read)
U: tool_result(Read)
A: tool_use(Grep)
U: tool_result(Grep)
→ Assistant: tool_use(Edit)

API 调用 4
前述有效消息
A: tool_use(Edit)
U: tool_result(Edit)
→ Assistant: tool_use(Bash)

API 调用 5
前述有效消息
A: tool_use(Bash)
U: tool_result(Bash)
→ Assistant: 最终回答
```

源码在工具执行完成后，下一次迭代的消息就是：

```ts
messages: [
  ...messagesForQuery,
  ...assistantMessages,
  ...toolResults,
]
```

然后再次进入模型调用。因此，不只是用户的多轮 prompt 会使上下文增长；**一次用户请求中的 Read、Grep、Edit、Bash 等工具循环，也会不断增加消息。**([GitHub](https://github.com/Rito-w/ClaudeCode/raw/refs/heads/main/src/query.ts))

---

## 4. 为什么不只发送一个 session 标记和新增内容

你的想法相当于：

```json
{
  "conversation_id": "abc123",
  "append": [
    {
      "role": "user",
      "content": "新的问题"
    }
  ]
}
```

这要求 API 服务端为每个 `conversation_id` 保存一份可变的、权威的会话状态。

但 Claude Code 使用的 Anthropic Messages API 在这个层面是**无状态 API**。官方文档明确要求：多轮对话由客户端提供此前的对话历史，每次请求都包含模型需要看到的消息。([Claude Platform Docs](https://docs.anthropic.com/en/api/prompt-validation?utm_source=chatgpt.com))

因此 Claude Code 不能只说：

```text
这是会话 abc，请接着上次说
```

因为基本的 Messages API 契约并不保证服务端持有“abc 上次的全部状态”。

从工程设计上看，这种方式虽然增加了请求数据量，但带来几个明显效果：

- 请求是自包含的，更容易重试。
- 不依赖某台服务端机器上的 sticky session。
- 本地可以编辑、分叉、恢复或压缩对话。
- 切换模型或 API 后端时，客户端仍掌握完整状态。
- 一次失败不会导致远端会话状态与本地状态不一致。

这些是无状态消息协议带来的工程结果，而不是说它在网络传输字节数上最省。

---

## 5. 那请求体确实会越来越长吗

**会，直到触发裁剪或 compact。**

例如：

```text
第 1 次请求：
system + CLAUDE.md + U1

第 2 次请求：
system + CLAUDE.md + U1 + A1 + U2

第 3 次请求：
system + CLAUDE.md + U1 + A1 + U2 + A2 + U3
```

从逻辑请求体和通常的 JSON 上传体积看，都会逐步增加。

但这里有两个不同的成本：

```text
A. 网络上传多少字节
B. 模型是否重新计算所有旧 token
```

Claude Code 没有完全消除 A，但通过 **prompt caching** 大幅优化 B。

---

## 6. 你说的“标记 + 新增内容”，其实以缓存形式存在

WTFisHarness 里提到的：

```ts
addCacheBreakpoints(...)
```

就是关键。

Claude Code 会在消息中设置 `cache_control` 断点。源码注释说明每个请求设置一个 message-level cache marker，普通请求通常放在最后一条消息上；某些 fork 请求会放在倒数第二条，以保护共享前缀缓存。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/refs/heads/main/src/services/api/claude.ts))

假设第 1 次请求是：

```text
[System][CLAUDE.md][U1][A1]
                         ↑ cache breakpoint
```

第 2 次：

```text
[System][CLAUDE.md][U1][A1][U2]
                         └── 已缓存前缀
```

客户端仍然发送完整逻辑内容：

```text
System + CLAUDE.md + U1 + A1 + U2
```

但服务端能够识别前面一致的 token 前缀，复用此前生成的 KV/cache，只重点处理新追加的 `U2`。

所以你的方案和 Claude Code 实际方案的差异是：

```text
你设想的方案：
服务端永久保存 conversation 状态
客户端只上传 delta

Claude Code 的方案：
客户端仍上传完整有效上下文
服务端通过 cache marker 复用相同前缀的模型计算
```

官方 prompt caching 文档也说明，缓存前缀的顺序涵盖：

```text
tools → system → messages
```

相同前缀可以 cache read，后面新增的消息作为新的 suffix 处理，从而降低延迟和输入 token 成本。([Claude Platform Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching?utm_source=chatgpt.com))

换句话说：

> **它实现的是“计算层面的增量”，而不是严格的“网络传输层面的增量”。**

---

## 7. 上下文特别长时如何处理

Claude Code 不是无限重发整个原始 transcript。

调用 API 前，源码大致进行：

```ts
messagesForQuery =
  getMessagesAfterCompactBoundary(messages)

messagesForQuery =
  applyToolResultBudget(messagesForQuery)

messagesForQuery =
  applyHistorySnip(messagesForQuery)

messagesForQuery =
  applyMicrocompact(messagesForQuery)

messagesForQuery =
  applyContextCollapse(messagesForQuery)

if (需要自动压缩) {
  messagesForQuery =
    compact(messagesForQuery)
}
```

也就是先执行：

```text
工具结果预算控制
→ 删除或缩短较旧的大型工具输出
→ history snip
→ microcompact
→ context collapse
→ 必要时 auto-compact
```

然后才把结果发给 API。([GitHub](https://github.com/Rito-w/ClaudeCode/raw/refs/heads/main/src/query.ts))

### compact 后发生什么

压缩前可能是：

```text
U1 A1
U2 A2
U3 A3
U4 A4
U5
```

压缩后会变成：

```text
CompactBoundary
Summary(U1～A3)
保留的近期消息 U4 A4
当前消息 U5
相关 attachments
```

`getMessagesAfterCompactBoundary()` 只返回最近一个 compact boundary 之后的有效上下文；构造压缩后消息时，源码依次放入 boundary、摘要消息、必须保留的近期消息、附件和 hook 结果。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/refs/heads/main/src/utils/messages.ts))

因此需要再区分：

```text
磁盘 transcript：
可能仍保存原始历史，用于恢复和查看

下一次 API 的 active context：
摘要 + 保留的近期消息
```

官方文档也说明 Claude Code 会在上下文窗口接近上限时自动 compact，用户可用 `/compact` 手动触发。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/hooks?utm_source=chatgpt.com))

---

## 8. 完整的多轮构建过程

可以用下面的伪代码概括：

```ts
async function onUserPrompt(prompt) {
  // 1. 新用户消息写入当前会话
  messages.push({
    role: "user",
    content: prompt,
  })

  // 2. 增量持久化到本地 JSONL
  recordTranscript(newMessages)

  // 3. 从完整会话里取“当前有效上下文”
  let active = getMessagesAfterCompactBoundary(messages)

  // 4. 控制上下文长度
  active = applyToolResultBudget(active)
  active = applyHistorySnip(active)
  active = applyMicrocompact(active)
  active = applyContextCollapse(active)

  if (shouldCompact(active)) {
    active = compactIntoSummary(active)
  }

  // 5. 注入 CLAUDE.md / memory
  active = prependUserContext(active, userContext)

  // 6. 转换成 Anthropic Messages API 格式
  active = normalizeMessages(active)
  active = repairToolUseToolResultPairs(active)
  active = stripExcessMedia(active)

  // 7. 添加 prompt cache 断点
  active = addCacheBreakpoints(active)

  // 8. 发送的是完整 active context
  return anthropic.messages.create({
    model,
    system: buildSystemPromptBlocks(),
    messages: active,
    tools: buildToolSchemas(),
  })
}
```

当模型返回工具调用时：

```ts
messages.push(assistantToolUse)

const result = await executeToolLocally()

messages.push({
  role: "user",
  content: {
    type: "tool_result",
    tool_use_id: assistantToolUse.id,
    content: result,
  },
})

再次执行上面的 API 构建过程
```

---

## 最后用一句话回答

Claude Code 的多轮状态模型是：

```text
内存 messages
+ 本地 JSONL transcript
        ↓
每次取最近 compact 后的有效历史
        ↓
裁剪 / 摘要 / 注入 CLAUDE.md
        ↓
构造完整 Anthropic messages 请求
        ↓
通过 cache_control 复用旧前缀计算
```

所以：

1. **多个用户 prompt 存在本地 `messages` 消息流中，同时增量写入 session JSONL。**
2. **每次 API 调用发送当前有效上下文的完整消息序列，不只是最新 prompt。**
3. **请求体会随消息增长，但不是无限增长；会裁剪大型工具结果并进行 compact。**
4. **你的“标记 + 新增内容”思路在 prompt caching 层面已经实现，但它复用的是模型计算缓存，不是让客户端只传网络 delta。**
5. **源码中的“完整发送”指完整的 active context，不等于把磁盘 transcript 中从第一天开始的所有原始消息永久重发。**

最后需要注意，你给出的 `Rito-w/ClaudeCode` 是根据发布包 source map 还原的非官方源码仓库，不是 Anthropic 官方维护的源码。它很适合分析实际结构，但具体函数和常量可能随 Claude Code 版本变化。([GitHub](https://github.com/Rito-w/ClaudeCode/tree/main))

---

# you asked

message time: 2026-07-11 18:58:17

[System][CLAUDE.md][U1][A1]
>
[System][CLAUDE.md][U1][A1][U2]

我问一下，就是说我在写U2的时候也可以去修改CLAUDE.md里面的内容，然后再发送U2，对吧？那么服务端就要重新建立cache了吧？

还有就是[System][CLAUDE.md][U1][A1][U2]这个结构到底抽象/high-level是怎么看的呀？
不是说有三部分吗？还是说有几部分啊？
system + message + 还有个什么来着？

---

# chatgpt response

我先把你这两个问题分开确认：一是 CLAUDE.md 在 U2 前修改后是否会让缓存失效，二是请求体到底应该按“几块”来理解。

**不完全是。**你当然可以在输入 U2 前修改 `CLAUDE.md`，但按你给的 WTFisHarness 和该仓库源码，**同一个 Claude Code 会话不一定会在每次用户输入前重新读取根目录的 `CLAUDE.md`**。

## 1. 修改 CLAUDE.md 后，U2 一定携带新内容吗？

在你给的源码中：

```ts
export const getUserContext = memoize(async () => {
  const claudeMd = getClaudeMds(...)
  return {
    ...(claudeMd && { claudeMd }),
    currentDate: ...
  }
})
```

源码注释直接写的是：

```ts
This context is prepended to each conversation,
and cached for the duration of the conversation.
```

也就是：

```text
会话启动
  ↓
读取 CLAUDE.md
  ↓
生成 userContext
  ↓
缓存 userContext
  ↓
U1、U2、U3 通常复用这个 userContext
```

官方文档也说，工作目录层级上的 `CLAUDE.md` 在 Claude Code 启动时完整加载；项目根目录的 `CLAUDE.md` 会在 `/compact` 后重新从磁盘读取并重新注入。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/context.ts))

因此，下面这种理解不一定成立：

```text
U1 之前：CLAUDE.md v1
修改文件为 v2
U2 请求：自动使用 CLAUDE.md v2
```

按该源码，更可能是：

```text
会话启动时缓存 CLAUDE.md v1

Request 1:
CLAUDE.md v1 + U1

你在磁盘上修改为 v2

Request 2:
仍可能是 CLAUDE.md v1 + U1 + A1 + U2
```

要确保根目录的新内容重新进入项目指令上下文，可靠方式是重新启动会话，或者触发会重新读取根 CLAUDE.md 的流程，例如 `/compact`。子目录里的 CLAUDE.md 则是按需加载，Claude 再次读取相应子目录文件时才可能重新进入上下文。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory))

一个特殊情况是：如果 Claude 自己通过 Edit 工具修改了 `CLAUDE.md`，这次 Edit 的操作和工具结果会出现在消息历史中，所以模型可能知道“文件被修改了”；但这不等于缓存的 `userContext.claudeMd` 已经重新读取。

---

## 2. 假设新 CLAUDE.md 确实进入 U2，会不会打破缓存？

**会打破从 CLAUDE.md 变化位置开始的前缀缓存，但不一定所有缓存都失效。**

旧请求：

```text
[Tools]
[System]
[CLAUDE.md v1]
[U1]
[A1]
```

新请求：

```text
[Tools]
[System]
[CLAUDE.md v2]   ← 从这里发生变化
[U1]
[A1]
[U2]
```

Prompt cache 要求缓存前缀完全一致，包括文本、图片和消息内容；Anthropic 的缓存匹配顺序是：

```text
tools → system → messages
```

因此：

```text
Tools：没变，可以继续命中对应缓存
System：没变，可以继续命中对应缓存
Messages：
  CLAUDE.md v1 ≠ CLAUDE.md v2
  从 CLAUDE.md 开始，原来的消息前缀不能继续命中
```

旧缓存不会必然被立即“删除”，而是旧前缀缓存暂时仍存在，但新请求无法使用它；服务端会从第一个不同内容开始重新处理，并为新前缀建立新的缓存。Prompt cache 默认依赖严格的前缀匹配。([Claude Platform Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching))

所以更准确的说法是：

> 修改 CLAUDE.md 不一定让 tools 和 system 缓存全部失效，但因为 CLAUDE.md 位于 messages 的很前面，它通常会导致后面的 U1、A1 等消息级前缀缓存一起失效。

这也是为什么频繁变化的内容放得越靠前，对缓存越不友好。

---

# 3. 到底是三部分，还是很多部分？

这里有两个不同抽象层次。

## API 协议层：三个主要上下文容器

WTFisHarness 说的“三块”是：

```text
1. system
2. messages
3. tools
```

对应实际请求：

```json
{
  "model": "claude-...",

  "system": [
    {
      "type": "text",
      "text": "Claude Code 身份、系统规则、环境信息……"
    }
  ],

  "messages": [
    {
      "role": "user",
      "content": "CLAUDE.md 等项目上下文"
    },
    {
      "role": "user",
      "content": "U1"
    },
    {
      "role": "assistant",
      "content": "A1"
    },
    {
      "role": "user",
      "content": "U2"
    }
  ],

  "tools": [
    {
      "name": "Read",
      "description": "...",
      "input_schema": {}
    },
    {
      "name": "Bash",
      "description": "...",
      "input_schema": {}
    }
  ],

  "max_tokens": 16000,
  "thinking": {},
  "metadata": {}
}
```

`model`、`max_tokens`、`thinking`、`metadata` 等也是请求字段，但通常不被归到“上下文三块”里。

---

## 内容语义层：可以再拆成六七类

从“这些内容实际上是什么”来看，则可以拆成：

```text
1. Claude Code 身份与全局规则
2. 当前环境、cwd、git 状态
3. CLAUDE.md / memory 项目指令
4. 用户历史消息 U1、U2……
5. assistant 历史回答 A1、A2……
6. tool_use 和 tool_result
7. 图片、PDF 等媒体
8. 工具定义 schemas
```

但它们最终都装进前面三个容器：

```text
system[]
├─ Claude Code 身份
├─ 全局规则
├─ 环境信息
└─ git 等系统上下文

messages[]
├─ CLAUDE.md / memory       role=user，meta
├─ U1                       role=user
├─ A1                       role=assistant
├─ tool_use                 role=assistant
├─ tool_result              role=user
├─ U2                       role=user
└─ 图片 / PDF               content block

tools[]
├─ Read schema
├─ Bash schema
├─ Edit schema
└─ MCP tool schemas
```

CLAUDE.md 官方也是作为 system prompt 之后的 user message 交付，而不是 system prompt 本身。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/memory))

---

# 4. 你的简写应该怎么修正

你原先写：

```text
[System][CLAUDE.md][U1][A1][U2]
```

作为“模型最终看到的扁平序列”基本可以，但它漏掉了 tools。

更完整的 high-level 表达是：

```text
[Tools]
[System]
[Messages:
    CLAUDE.md,
    U1,
    A1,
    U2
]
```

或者写成：

```text
Request 2
├── tools[]
│   └── Read / Bash / Edit / ...
│
├── system[]
│   ├── Claude Code identity
│   ├── static instructions
│   ├── environment
│   └── git/system context
│
└── messages[]
    ├── user(meta): CLAUDE.md
    ├── user: U1
    ├── assistant: A1
    └── user: U2
```

在 prompt cache 的扁平匹配视角下，则是：

```text
Tools
  ↓
System
  ↓
Messages[0]
  ↓
Messages[1]
  ↓
Messages[2]
  ↓
...
```

Anthropic 明确说明，缓存前缀覆盖 `tools`、`system`、`messages`，顺序也是如此。([Claude Platform Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching))

---

## 5. 带工具调用时是什么结构

假设 U1 导致 Claude 读取文件：

```text
messages[]
├─ user(meta): CLAUDE.md
├─ user: U1
├─ assistant:
│   └─ tool_use(Read, id=tool_01)
├─ user:
│   └─ tool_result(tool_use_id=tool_01)
├─ assistant: A1
└─ user: U2
```

所以 `tool_result` 不是第四个顶层部分。

它属于：

```text
messages[]
  └── role=user
      └── content block type=tool_result
```

同理，图片通常也是：

```text
messages[]
  └── role=user
      └── content block type=image
```

---

## 一句话总结

你可以同时保留两个模型：

```text
协议模型：
Request = tools + system + messages
```

以及：

```text
消息模型：
messages =
  CLAUDE.md
  + U1
  + A1
  + tool_use/result
  + U2
  + ...
```

而关于修改 CLAUDE.md：

```text
修改磁盘文件
≠ 当前会话一定立即刷新 userContext
```

只有当新 CLAUDE.md 确实被重新读取并注入后，它才会改变消息前缀；这时通常会导致 **CLAUDE.md 之后的消息级缓存失效并重新建立**，但更前面的稳定 tools/system 缓存仍可能继续复用。

---

# you asked

message time: 2026-07-11 19:18:02

如何异步解析LLM发送过来的内容，如何马上调用tool，以及获得的tool-result是马上填入message里面，然后接着调用API的吗？那在这过程中harness就只能等对吧？等LLM发来完整的tool-calling，然后马上就异步解析，马上使用tool，然后就得等tool-result是吧？获得了tool-result就把结果贴到message里面，然后接着调用API对吧？那我在前面看到的compact是什么？ClaudeCode的harness会对tool-result进行一定程度的压缩吗？如果有的话他是怎么压缩的呀？
不知道我上面的理解有没有问题？

还有就是这个Tool部分是工具注册表吧，那这个和MCP 或者是 Skill有什么区别呢？在调用上面又有什么区别呢？展开讲讲

---

# chatgpt response

你的总体理解接近正确，但要补上两个关键细节：Claude Code通常能在流式事件里尽早识别“正在形成的 tool_use”，但一般要等该工具调用的参数完整、消息块结束后才安全执行；而 compact 与“裁剪单个 tool_result”是两套不同机制。接下来我按源码把调用链和 Tool/MCP/Skill 分开讲。

你的理解整体正确，但有三个关键修正：

1. Claude Code **不需要等整条 assistant 回复全部生成完**才启动工具；它通常只需等某个 `tool_use` 内容块的参数完整。
2. 工具可以和后续模型流式输出部分重叠执行，但下一次 API 调用仍要等当前响应结束，并取得必要的工具结果。
3. `compact` 不等于简单截断 tool result。Claude Code 对上下文有“立即卸载大结果、清理旧结果、整段会话摘要”几层不同机制。

以下源码分析基于你指定的 `Rito-w/ClaudeCode`。该仓库是从 npm source map 还原的非官方源码，因此适合研究实现，但不应当作稳定的官方接口。([GitHub](https://github.com/Rito-w/ClaudeCode/tree/main))

# 一、LLM 的流式 tool call 是怎么被解析的

Anthropic 流式 API 返回的是 SSE 事件，不是一次性返回完整 JSON。

一个工具调用大致这样到达：

```text
message_start

content_block_start
  type = tool_use
  id   = toolu_01
  name = Read

content_block_delta
  partial_json = "{\"file_path\":"

content_block_delta
  partial_json = "\"src/app.ts\"}"

content_block_stop

message_delta
message_stop
```

其中工具参数是多个 `input_json_delta.partial_json`。官方建议持续拼接字符串，收到对应的 `content_block_stop` 后再解析成完整 JSON，因为流式过程中它可能还是不完整甚至非法的 JSON。([Claude Platform](https://platform.claude.com/docs/en/build-with-claude/streaming))

Claude Code 源码也采用这一策略：

```ts
if (delta.type === 'input_json_delta') {
  contentBlock.input += delta.partial_json
}
```

而且源码注释明确说明，它故意不用 SDK 每次增量都做 partial parse 的高级封装，因为每来一个 delta 就重新解析会造成近似 O(n²) 的开销；Claude Code 自己只累积字符串。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/api/claude.ts))

所以它不是这样：

```text
收到 “{"file_”
→ 猜测参数
→ 马上执行工具
```

而是：

```text
累计 partial_json
→ 收到 content_block_stop
→ 得到完整 tool_use block
→ 校验 input schema
→ 执行工具
```

# 二、需要等整条 LLM 回复结束吗？

**不一定。**

当前还原源码是在某个内容块收到 `content_block_stop` 后，就构造并 `yield` 一个完整的 assistant 内容块。也就是说，只要一个工具调用块闭合了，就可以把它交给工具执行器，不需要等整个 `message_stop`。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/api/claude.ts))

流程大致是：

```ts
for await (const message of modelStream) {
  if (message.type === 'assistant') {
    const toolUseBlocks = findToolUseBlocks(message)

    for (const toolUse of toolUseBlocks) {
      streamingToolExecutor.addTool(toolUse, message)
    }
  }

  for (const completed of streamingToolExecutor.getCompletedResults()) {
    toolResults.push(completed)
  }
}
```

源码里确实是从流中拿到完整 `tool_use` 后立即调用 `addTool()`；同时还会不断调用 `getCompletedResults()`，把已经执行完的结果取出来。因此，工具执行和模型继续输出后续内容可以发生重叠。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/query.ts))

可以画成：

```text
时间 ───────────────────────────────────────────>

LLM SSE:
  text ── tool_use#1 完整 ── tool_use#2 完整 ── message_stop
                  │                    │
                  ▼                    ▼
Harness:
             执行 Tool#1          执行 Tool#2
             ├──────────┤         ├─────────┤
                        result#1             result#2

下一次 API:
                                      等流结束及必要结果
                                                │
                                                ▼
                                           Request #2
```

所以“马上调用工具”的精确定义是：

> **一旦某个 tool-use block 的参数完整、schema 校验通过、权限允许、并且并发条件满足，就尽快开始执行。**

并不是等整条回答，也不是拿半截 JSON 就执行。

# 三、Harness 在这个过程中是不是只能等？

从用户任务的角度：**要等。**

从程序并发的角度：**不完全是空等。**

Harness 可以同时做这些事情：

```text
继续消费 LLM SSE
执行已经完整的工具调用
显示工具执行进度
接收其他已经闭合的 tool call
并行运行安全的工具
处理取消、权限确认和错误
```

源码中的 `StreamingToolExecutor` 专门用于“工具一边从流里出现，一边执行”。它会查询每个工具的 `isConcurrencySafe()`：

- 都是并发安全工具时，可以并行执行。
- 遇到不安全或具有副作用的工具，会保守地串行或独占执行。
- 即使工具完成顺序不同，结果仍会按调用顺序管理，以保持消息结构稳定。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/tools/StreamingToolExecutor.ts))

例如：

```text
Read(file A)    ─┐
Read(file B)    ─┼─ 可以并行
Grep(pattern)   ─┘

Edit(file A)     ── 通常需要更保守
Bash(rm ...)     ── 可能需要权限确认并独占
```

但是，在开始下一次模型调用前，Claude Code 一般还需要：

1. 当前 API 响应流结束；
2. 获取尚未结束的工具结果；
3. 为每个 `tool_use` 配上对应的 `tool_result`；
4. 构造下一轮完整消息历史。

流结束后，源码会调用：

```ts
streamingToolExecutor.getRemainingResults()
```

等待剩余工具，并且在中断或错误情况下也会生成合成的错误 `tool_result`，避免出现孤立的 `tool_use`。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/query.ts))

所以：

```text
异步
≠ 不需要等待结果

异步
= 等待期间可以消费其他流事件、启动其他工具、更新 UI
```

# 四、tool-result 得到后是不是马上放进 messages？

逻辑上是的，但可以再分成两步。

## 第一步：工具结果进入本轮的临时 `toolResults`

工具执行完成后，结果被正规化为：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01",
      "content": "文件内容……"
    }
  ]
}
```

然后放进本轮的 `toolResults` 数组。

注意它的 role 是 `user`，因为 Anthropic Messages API 规定客户端执行结果通过 user 消息回填；`tool_use_id` 负责和 assistant 的调用配对。

## 第二步：构造下一轮 active messages

工具批次完成后，下一轮状态是：

```ts
messages: [
  ...messagesForQuery,
  ...assistantMessages,
  ...toolResults,
]
```

然后进入下一轮循环，重新构造 API 请求。源码里的 `next_turn` 状态就是这样拼接的。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/query.ts))

所以完整过程是：

```text
API Request #1
    ↓
LLM 输出 assistant/tool_use
    ↓
Harness 本地执行工具
    ↓
获得 user/tool_result
    ↓
activeMessages =
    oldMessages
    + assistant tool_use
    + user tool_result
    ↓
API Request #2
```

重点是：

> tool result 不能“写回正在进行的那一个 HTTP 响应流”。

当前响应流是服务器到客户端的输出通道。要让模型看见结果，必须结束或完成当前调用后，发起另一次 Messages API 请求。

# 五、一个模型回复里有多个工具调用时

例如模型输出：

```json
[
  {
    "type": "tool_use",
    "id": "tool_1",
    "name": "Read",
    "input": {"file_path": "a.ts"}
  },
  {
    "type": "tool_use",
    "id": "tool_2",
    "name": "Read",
    "input": {"file_path": "b.ts"}
  }
]
```

Harness 可以在 `tool_1` 的内容块结束时就启动它，然后继续接收 `tool_2`。

最后下一轮消息可能是：

```text
assistant:
  tool_use tool_1
  tool_use tool_2

user:
  tool_result tool_1
  tool_result tool_2
```

而不是每遇到一个工具就必须立即单独调用一次模型：

```text
不一定是：
模型 → Tool1 → 模型 → Tool2 → 模型

也可能是：
模型 → [Tool1, Tool2, Tool3]
          ↓      ↓      ↓
       并发/调度执行
          ↓      ↓      ↓
模型 ← [Result1, Result2, Result3]
```

这可以显著减少 API 往返。

# 六、compact 到底是什么？

这里最容易混淆，因为 Claude Code 至少有三层“减少上下文”的机制。

## 第一层：单个超大 tool result 立即卸载到磁盘

假设 Bash 返回了 500KB 日志。

Claude Code 不一定把 500KB 全部塞进下一轮消息，而是把完整结果写进会话的工具结果目录，然后把 tool result 替换成类似：

```text
<persisted-output>
Output too large (500 KB).
Full output saved to:
~/.claude/projects/.../tool-results/toolu_01.txt

Preview (first 2 KB):
前面的一小段日志……
...
</persisted-output>
```

还原源码里的 preview 大小是 2000 bytes。这里不是 LLM 摘要，而是：

```text
完整输出 → 磁盘文件
消息上下文 → 文件路径 + 前 2KB 预览
```

模型需要更多内容时，可以再调用 Read/Grep 读取保存的文件。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/utils/toolResultStorage.ts))

不同工具可以设置自己的 `maxResultSizeChars`。MCP 工具也有输出控制：官方文档给出的默认 MCP 最大输出为 25,000 tokens，超过 10,000 tokens会显示警告；MCP 工具还能通过元数据声明自己的结果大小上限。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/utils/toolResultStorage.ts))

这层更适合叫：

> **offload / persist，不是 compact summary。**

## 第二层：旧 tool result 的 microcompact

随着会话继续，几轮以前的大型 Read、Bash、Grep 结果可能已经不重要。

Claude Code 的 microcompact 可以把旧内容替换成：

```text
[Old tool result content cleared]
```

源码列出的可清理工具包括 Read、shell、Grep、Glob、WebSearch、WebFetch、Edit 和 Write。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/compact/microCompact.ts))

例如原历史：

```text
A: tool_use Bash("npm test")
U: tool_result "长达 30,000 token 的测试日志"
```

清理后：

```text
A: tool_use Bash("npm test")
U: tool_result "[Old tool result content cleared]"
```

这里仍然保留：

- 工具被调用过；
- 工具名称和输入；
- `tool_use_id/tool_result` 配对；
- 事件顺序。

只是删除旧输出正文。

这也不是语义摘要，而是结构性清理。

## 第三层：真正的 full compact

`/compact` 或自动 compact 才是完整的语义压缩。

Claude Code 会另外调用一次模型，让模型总结此前会话。源码中的 compact prompt 要求摘要保留：

- 用户明确提出过什么；
- 做过哪些操作；
- 技术概念和架构决策；
- 修改过哪些文件和代码；
- 遇到的错误和解决方法；
- 未完成任务；
- 当前正在进行的工作。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/compact/prompt.ts))

然后历史从：

```text
U1
A1
tool_use
tool_result 很长
A2
U2
A3
tool_use
tool_result
...
```

变成：

```text
CompactBoundary

Summary:
  用户目标……
  已检查文件……
  已修改代码……
  测试结果……
  尚未完成……

近期保留的原始消息
当前用户消息
```

所以 `compact` 是：

```text
旧会话的语义摘要
+ 一段近期原始尾部
```

而不是：

```text
单纯 gzip
或
只裁剪 tool result
```

# 七、调用 API 前，几层机制的顺序

可以近似理解为：

```text
原始 active messages
    ↓
对单个过大 tool result：写磁盘 + preview
    ↓
应用 tool-result 总预算
    ↓
snip / microcompact：清掉较旧、价值较低的结果
    ↓
必要时 full compact：旧会话变成语义摘要
    ↓
注入 CLAUDE.md / system / tools
    ↓
发送 API
```

还原源码显示 `applyToolResultBudget()` 位于每轮请求准备阶段，并且会维持替换状态，避免同一个历史结果在不同轮次时而完整、时而被替换，否则会破坏 prompt cache 的字节前缀稳定性。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/query.ts))

因此 Claude Code 的原则不是“每次随便再压一点”，而是尽量让已经发送过的历史前缀保持稳定。

---

# 八、Tool 部分是不是工具注册表？

可以说是，但需要区分两个概念。

## Harness 内部的运行时注册表

Claude Code 内部有真正的工具对象：

```ts
Tool {
  name
  description
  inputSchema
  isConcurrencySafe()
  call()
  mapToolResultToToolResultBlockParam()
  maxResultSizeChars
  ...
}
```

这些对象包含真正的执行代码。

## 发给模型的 `tools[]`

API 请求里的 `tools[]` 是注册表的**模型可见投影**：

```json
{
  "name": "Read",
  "description": "Reads a file...",
  "input_schema": {
    "type": "object",
    "properties": {
      "file_path": {"type": "string"}
    },
    "required": ["file_path"]
  }
}
```

模型只看得到：

```text
工具叫什么
什么时候用
参数长什么样
```

模型看不到工具的 TypeScript 实现。

所以更精确地说：

```text
运行时 Tool registry
        │
        ├── 执行实现
        ├── 权限规则
        ├── 并发规则
        └── 结果格式化
        │
        ▼ 转换
API tools[]
        ├── name
        ├── description
        └── input_schema
```

# 九、Tool、MCP、Skill 的根本区别

| 概念 | 本质 | 模型如何触发 | Harness 做什么 | 最终进入上下文的东西 |
|---|---|---|---|---|
| Built-in Tool | Claude Code 内置可执行函数 | `assistant/tool_use` | 本地调用实现 | `user/tool_result` |
| MCP Tool | 外部 MCP server 提供的可执行函数 | 同样是 `assistant/tool_use` | 通过 MCP client 请求 server | `user/tool_result` |
| Skill | 一包可复用的提示词和工作流程 | `/skill` 或通用 `Skill` 工具 | 加载并展开 `SKILL.md` | Skill 指令消息 |
| MCP Resource | 外部可读取资源 | 用户 `@resource` 或资源读取工具 | 从 MCP server 获取 | attachment/message 内容 |
| MCP Prompt | MCP server 提供的提示模板 | `/mcp__server__prompt` | 获取并展开 prompt | 直接注入 conversation |

## 1. Built-in Tool：执行能力

例如：

```text
Read
Edit
Write
Bash
Grep
Glob
```

调用链是：

```text
LLM:
  tool_use {
    name: "Read",
    input: {file_path: "src/a.ts"}
  }

Claude Code:
  找到本地 ReadTool
  → 权限检查
  → 执行文件读取
  → 格式化结果

LLM 下一轮:
  user/tool_result
```

这是最直接的“函数调用”。

## 2. MCP：工具的外部供应与通信协议

MCP 不是与 Tool 平行的另一种模型调用格式。

它更像：

> **外部系统通过统一协议，把工具注册进 Claude Code。**

例如 GitHub MCP server 提供：

```text
mcp__github__get_issue
mcp__github__create_pull_request
mcp__github__list_reviews
```

从模型角度，它们仍然是普通 tools：

```json
{
  "type": "tool_use",
  "name": "mcp__github__get_issue",
  "input": {
    "owner": "foo",
    "repo": "bar",
    "issue_number": 123
  }
}
```

区别只在 Harness 的执行后端：

```text
Built-in Read
→ 调本进程 TypeScript 函数

MCP GitHub tool
→ Claude Code MCP client
→ HTTP / stdio
→ MCP server
→ GitHub API
→ MCP response
```

最后两者都会变成：

```text
user/tool_result
```

官方也将 MCP 定义为连接外部工具、数据库和 API 的开放集成标准。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/mcp))

现代 Claude Code 默认还会延迟加载大量 MCP tool schema：

```text
会话启动：
  只提供 MCP server 的简要说明、工具搜索能力

真正需要 GitHub 工具：
  Claude 调用 ToolSearch
  → 找到相关 MCP 工具
  → 相关 schema 才进入上下文
```

这样接入几十个 MCP server 时，不必把所有工具 schema 都长期塞进上下文。官方文档称 Tool Search 默认启用，只有实际使用的 MCP 工具才进入上下文。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/mcp))

另外，MCP 不只提供 tools，还能提供：

- Resources：作为附件引入；
- Prompts：作为 slash command 展开；
- Elicitation：执行中请求用户补充表单或授权。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/mcp))

## 3. Skill：提示词与工作流

Skill 的核心是 `SKILL.md`：

```markdown
---
name: fix-issue
description: Fix a GitHub issue and verify the change
allowed-tools: Read, Grep, Edit, Bash, mcp__github__get_issue
---

1. Read the issue.
2. Locate the affected code.
3. Reproduce the bug.
4. Apply a minimal fix.
5. Run tests.
6. Summarize the result.
```

它本身通常不是一个外部 API，也不是实现 `Read()` 或 `createPullRequest()` 的函数。

它描述的是：

```text
什么时候应该启用这套知识
任务应该按什么步骤做
应该优先注意什么
可以使用哪些已有工具
```

Claude Code 平时只把 Skill 的名称和 description 放进上下文；真正调用时，完整渲染后的 `SKILL.md` 才作为一条消息进入会话，并在后续会话中保留。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/skills))

Skill 可以由两种方式触发：

```text
用户手动：
/fix-issue 123

模型自动：
assistant → Skill(fix-issue 123)
```

官方文档明确说明，Claude 可通过 `Skill` 工具调用允许自动调用的 Skills，也可以通过权限规则允许或拒绝具体 Skill。([Claude Platform Docs](https://docs.anthropic.com/en/docs/claude-code/skills))

Skill 加载完成后，模型再按 Skill 指令调用现有工具：

```text
Skill(fix-issue)
    ↓
加载工作流说明
    ↓
mcp__github__get_issue
    ↓
Read / Grep
    ↓
Edit
    ↓
Bash(test)
```

因此：

```text
Tool = 能做什么
MCP  = 外部能力怎么接进来
Skill = 应该如何组织这些能力完成任务
```

# 十、一个三者结合的完整例子

用户输入：

```text
修复 GitHub issue #123，并提交 PR
```

可能发生：

```text
1. Claude 发现 fix-github-issue Skill
   assistant:
     Skill("fix-github-issue", "123")

2. Harness 加载 SKILL.md
   conversation:
     “先读取 issue，复现问题，修改，测试，提交 PR……”

3. Claude 调用 MCP Tool
   assistant:
     tool_use mcp__github__get_issue(issue=123)

4. Harness 通过 MCP server 获取 issue
   user:
     tool_result "登录时 refresh token 未更新……"

5. Claude 调用 Built-in Tools
   Read → Grep → Edit → Bash

6. 每次结果作为 tool_result 回填

7. Claude 调用 MCP Tool
   mcp__github__create_pull_request(...)

8. 最终自然语言总结
```

在这里：

```text
Skill
= 工作流程的大脑说明书

MCP
= GitHub 外部连接通道

Tools
= 实际执行动作的函数接口

Harness
= 负责流解析、权限、调度、执行、回填和下一轮 API 调用
```

# 最后把你的理解校准成一句伪代码

```ts
while (true) {
  const stream = callLLM({
    system,
    messages,
    tools: visibleToolSchemas,
  })

  const assistantMessages = []
  const runningTools = []

  for await (const event of stream) {
    accumulateStreamEvent(event)

    if (event.closesCompleteToolUseBlock) {
      const toolUse = parseAndValidate(event.block)

      // 不必等整个 assistant message 结束
      runningTools.push(
        executor.startAsSoonAsAllowed(toolUse)
      )
    }

    collectAlreadyCompletedToolResults()
  }

  // 当前模型流结束，但部分工具可能还在执行
  const toolResults = await executor.getRemainingResults()

  if (toolResults.length === 0) {
    break
  }

  toolResults = persistOrTrimOversizedResults(toolResults)

  messages = [
    ...messages,
    ...assistantMessages,
    ...toolResults,
  ]

  messages = maybeMicrocompact(messages)
  messages = maybeFullCompact(messages)

  // 以新请求继续 agent loop
}
```

最精确的总结是：

> Claude Code 会流式累积工具参数；某个 `tool_use` block 一旦完整，就可以在权限和并发规则允许时立即执行，甚至与模型继续输出重叠。当前流结束后，Harness 等待剩余工具结果，把它们变成 `role=user/type=tool_result` 加入 active messages，然后重新发送下一次 API 请求。大型结果会先卸载到磁盘并留下预览，旧结果可能被 microcompact 清空，而真正的 compact 是通过额外模型调用，把较老的整段会话语义总结成较短上下文。

---

# you asked

message time: 2026-07-11 19:39:54

上面涉及的所有内容，在codexCLI里面又是怎么样的呢？codex的message是怎么存的呢？我咋记得codex会在本地跑一个轻量的SQL，对吧？他又是如何进行多轮的会话和交互的，他的tool-calling和tool-result的方式和Claude一样吗？codex的high-level怎么看？等等等等........
https://github.com/openai/codex

---

# chatgpt response

我会按“存储层、请求构建、多轮状态机、流式 tool calling、compact/rollout、MCP/Skill 对应物”六层拆开，并直接对照 `openai/codex` 当前源码与官方文档。

已经确认你记得的 SQLite 是存在的，但它不是“每条 message 的唯一真相源”：Codex 当前把完整会话事件保存在 rollout JSONL，SQLite 主要承担线程元数据、索引、分页和快速查询。下一步我正在核对 Responses API 是否每次重发全量 `input[]`，以及 WebSocket 下何时改用 `previous_response_id` 增量续接。

一个重要差异已经明确：Codex 在“逻辑层”仍然每次从会话历史构造完整 `input[]`；但当前实现若走 Responses WebSocket，会在**同一个用户 turn 内**检测严格前缀延伸，并改发 `previous_response_id + 新增 items`。这比 Claude Code 更接近你前面设想的增量协议。

你记得对：**当前 Codex CLI 确实维护一个本地 SQLite 状态库**。但要修正一个容易产生的误解：

> SQLite 不是完整会话消息的唯一存储。  
> Codex 的完整会话事件主要保存在 rollout JSONL；SQLite 更像线程索引、元数据和可查询的物化状态。

而且 Codex 在 API 协议和增量调用方面，确实与 Claude Code 有一些关键差别。

---

# 一、先建立 Codex 的总体模型

Claude Code 的 Anthropic 请求可以抽象为：

```text
Claude Code
├── system: TextBlock[]
├── messages: Message[]
└── tools: Tool[]
```

Codex 使用 OpenAI Responses API，核心结构是：

```text
Codex
├── instructions: String
├── input: ResponseItem[]
└── tools: ToolSpec[]
```

再附加：

```text
model
reasoning
parallel_tool_calls
stream
prompt_cache_key
store
text/output schema
metadata
```

Codex 源码里的 `Prompt` 本身就包含：

```rust
pub struct Prompt {
    pub input: Vec<ResponseItem>,
    pub tools: Vec<ToolSpec>,
    pub parallel_tool_calls: bool,
    pub base_instructions: Cow<'static, str>,
    pub output_schema: Option<Value>,
}
```

随后 `build_responses_request()` 把 `base_instructions` 放到顶层 `instructions`，把会话历史放到 `input[]`，把模型可用的工具定义放到 `tools[]`。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client_common.rs))

因此 Codex 最适合用下面这个 high-level 模型理解：

```text
Request =
    instructions
  + active input history
  + visible tool schemas
  + reasoning/cache/stream configuration
```

---

# 二、`input[]` 不只是普通 message

Anthropic Messages API 主要围绕：

```text
user message
assistant message
tool_use block
tool_result block
```

Codex 的 Responses API 更“事件化”。`input[]` 可以同时包含：

```text
message
function_call
function_call_output
custom_tool_call
custom_tool_call_output
local_shell_call
tool_search_call
tool_search_output
reasoning
image
compaction item
其他响应条目
```

所以一个真实的 Codex 历史可能长这样：

```json
{
  "instructions": "You are Codex ...",

  "input": [
    {
      "type": "message",
      "role": "developer",
      "content": "项目环境和指令……"
    },
    {
      "type": "message",
      "role": "user",
      "content": "检查登录失败的问题"
    },
    {
      "type": "function_call",
      "name": "shell_command",
      "arguments": "{\"command\":\"rg login src\"}",
      "call_id": "call_01"
    },
    {
      "type": "function_call_output",
      "call_id": "call_01",
      "output": "src/auth/login.rs:..."
    },
    {
      "type": "message",
      "role": "assistant",
      "content": "问题出在 token 刷新逻辑。"
    }
  ],

  "tools": [
    {
      "type": "function",
      "name": "shell_command",
      "description": "...",
      "parameters": {}
    }
  ]
}
```

也就是说，在 Codex 里：

```text
工具调用和工具结果
不是必须包装成一对 user/assistant message

它们本身就是 input[] 中的独立 ResponseItem
```

源码中的 `ResponseItem` 枚举明确覆盖了普通消息、函数调用、函数输出、custom tool、shell、reasoning、图片和 compact 等类型。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client_common.rs))

---

# 三、Codex 的 message 到底存在哪里

需要区分四层。

## 1. 内存中的活动历史

当前运行的 thread 在内存中有一个类似：

```text
ConversationHistory<ResponseItem>
```

的活动历史。

它保存当前模型下一次调用需要看到的有效条目：

```text
initial context
user messages
assistant messages
function calls
function outputs
reasoning items
compaction replacement history
```

每次 sampling 前，Codex 会：

```rust
session
    .clone_history()
    .await
    .for_prompt(...)
```

把当前活动历史转换成即将提交给模型的 `Vec<ResponseItem>`。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/session/turn.rs))

---

## 2. Rollout JSONL：完整会话事件日志

Codex 会把 thread 的 canonical rollout 持久化为 JSONL。

源码直接把它描述为：

> Writes canonical session rollout items to JSONL.

文件大致位于：

```text
~/.codex/sessions/YYYY/MM/DD/
    rollout-<timestamp>-<thread-uuid>.jsonl
```

里面不是只有用户文本，而是按发生顺序记录：

```text
session metadata
user message
context item
model response item
function call
function output
token usage
compaction
turn lifecycle event
其他 rollout item
```

因此，**真正适合恢复完整 thread 的核心记录是 rollout JSONL**。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/recorder.rs))

---

## 3. SQLite：线程索引和状态库

你记得的轻量 SQL 就是这一层。

SQLite 中的 `threads` 表会保存：

```text
thread id
rollout_path
created_at / updated_at
source
model provider
cwd
thread title
sandbox policy
approval policy
token usage
是否 archived
git 信息
```

特别重要的是，它保存了 `rollout_path`，也就是指向对应 JSONL 会话记录的路径。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/state/migrations/0001_threads.sql))

因此更准确的结构是：

```text
SQLite
└── thread metadata / index / searchable state
       │
       └── rollout_path
              │
              ▼
         rollout JSONL
         完整事件和消息记录
```

源码测试还显示，Codex 可以扫描已有 rollout 并回填 SQLite 中的线程元数据。由此可以推断，SQLite 是方便查询和管理的状态层，而 rollout 才是更接近原始会话事实来源的记录。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/recorder_tests.rs))

SQLite 文件采用版本化名称，例如：

```text
state_<version>.sqlite
```

具体版本号属于实现细节，可能随 Codex 升级变化。

---

## 4. `history.jsonl`：用户输入历史

还有一个容易混淆的文件：

```text
~/.codex/history.jsonl
```

它记录的主要是用户提交过的 prompt，结构类似：

```json
{
  "session_id": "...",
  "ts": 1780000000,
  "text": "帮我修复这个测试"
}
```

它更像终端里的“历史命令召回”，不是完整对话 transcript，不包含完整的模型响应和工具调用链。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/message-history/src/lib.rs))

所以四层可以总结为：

| 层 | 作用 |
|---|---|
| 内存 `ConversationHistory` | 当前 API 调用所需的活动上下文 |
| rollout JSONL | 完整 thread 的事件和会话记录 |
| SQLite | thread 元数据、索引、列表、搜索和状态 |
| `history.jsonl` | 用户历史 prompt 的快捷召回 |

---

# 四、Codex 的多轮会话如何运行

Codex 最好区分三个层次：

```text
Thread
└── User Turn
    └── 一个或多个 Sampling Request
```

## Thread

对应一个可恢复的长会话：

```text
U1 → A1
U2 → A2
U3 → A3
```

它有 thread ID、rollout JSONL 和 SQLite 元数据。

## User Turn

用户按一次回车提交一个任务：

```text
修复登录问题，并运行测试
```

整个过程中可能触发多个工具调用和多次模型 API 请求，但从用户视角仍属于一个 turn。

## Sampling Request

每一次真正调用 Responses API 是一个 sampling request。

例如一次用户 turn：

```text
Sampling #1
用户问题
→ 模型返回 function_call: 读取文件

执行工具

Sampling #2
原有上下文 + function call + function output
→ 模型返回 function_call: 修改文件

执行工具

Sampling #3
原有上下文 + 新工具结果
→ 模型返回 function_call: 运行测试

执行工具

Sampling #4
原有上下文 + 测试结果
→ 模型给最终回答
```

Codex 源码里的 `run_turn` 注释就说明：模型可能返回 function call；Codex 执行后，把输出提交给下一次 sampling；直到模型只返回最终 assistant 内容，当前 turn 才完成。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/session/turn.rs))

---

# 五、用户输入 U1、U2 时如何构建

假设第一轮：

```text
U1：分析这个项目
A1：项目由三层组成……
```

第二轮用户输入：

```text
U2：重点看一下数据库层
```

逻辑上的下一次 Prompt 是：

```text
instructions:
    Codex 基础系统指令

input:
    初始开发者/项目上下文
    U1
    A1
    U2

tools:
    shell_command
    apply_patch
    MCP tools
    dynamic tools
```

也就是：

```text
Prompt₂ =
    BaseInstructions
  + ActiveHistory(U1, A1)
  + U2
  + CurrentToolSpecs
```

每个用户 turn 开始时，Codex 还会记录当前上下文变化、用户输入，以及本轮选中的 Skill 或 Plugin 注入项，然后把它们加入 conversation history。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/session/turn.rs))

---

# 六、它每次也会发送完整历史吗？

这里是 Codex 和 Claude Code 最值得注意的差别。

## 逻辑层：是的，始终构造完整 active history

每次 sampling 前，Codex 都会从：

```text
ConversationHistory
```

重新生成完整的：

```text
Vec<ResponseItem>
```

因此从 agent 核心的视角看，它不是只保存一个新 tool result 就忘掉旧内容，而是每次构造当前完整有效上下文。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/session/turn.rs))

## 普通 HTTP Responses 调用：发送完整 `input[]`

常规 Responses HTTP 请求会包含构建好的完整 `input`，并带上：

```text
prompt_cache_key = thread_id
```

正常 OpenAI provider 的请求通常使用：

```text
store: false
```

这意味着 Codex 不把服务端的某个持久 conversation object 当成本地 thread 的权威存储；本地 rollout 和活动历史仍是主状态。相同前缀主要通过 prompt cache 加速。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

---

# 七、但 Codex 确实支持你说的“只发增量”

**在特定条件下支持。**

当前 Codex 的 Responses WebSocket 实现，会为一个用户 turn 创建一个 `ModelClientSession`。这个 session 内可以发生多次 sampling request。

如果第二次请求是第一次请求的严格前缀扩展：

```text
旧 input:
[A, B, C]

新 input:
[A, B, C, D, E]
```

而且模型、工具配置、instructions 等重要字段没有变化，那么 Codex 可以发送：

```text
previous_response_id = 上一次 response ID
input = [D, E]
```

而不是重新传：

```text
[A, B, C, D, E]
```

这正接近你之前设想的：

```text
一个标记
+ 新产生的 user/tool-result 内容
```

Codex 的 WebSocket session 会保存上一份请求和 response ID，检测当前请求是否只是严格追加；匹配时使用 `previous_response_id` 和新增 items，不匹配则回退到完整请求。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

但有一个重要边界：

> 这个增量链主要是同一个用户 turn 内的优化，而不是整个 thread 永远依赖一个服务端 session。

例如：

```text
用户提交 U1
    Sampling 1
    Tool result 1
    Sampling 2  ← 可 previous_response_id + delta
    Tool result 2
    Sampling 3  ← 可继续 delta
完成 U1 turn
```

当用户后来提交 U2 时，Codex 通常会创建新的 turn-scoped `ModelClientSession`，重新从本地活动历史构造逻辑 prompt。新的用户 turn 不保证继续使用前一个 turn 的 `previous_response_id` 链。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

因此可以这样总结：

```text
跨用户 turn：
通常重新构建完整 active input
+ prompt cache

同一个用户 turn 内的多次工具循环：
WebSocket 可以 previous_response_id
+ 只发送新增 ResponseItems
```

这一点比 Claude Code 当前常见的 Anthropic Messages 调用更接近真正的网络增量协议。

---

# 八、Codex 的工具调用是如何流式执行的

Codex 收到 Responses API 的流式事件后，会不断处理：

```text
text delta
reasoning delta
tool argument delta
completed output item
response completed
```

对于工具参数增量，它可以即时显示到 UI 或 diff consumer，但**不会根据半截 JSON 参数直接执行工具**。

例如模型流式输出：

```text
{"command":
"cargo test",
"timeout_ms":
120000}
```

Codex 会先累积这些参数。

当收到完整的：

```text
OutputItemDone(FunctionCall)
```

时，才认为这次工具调用已经可以安全分派。

随后：

```text
complete FunctionCall
    ↓
ToolRouter 查找执行器
    ↓
权限与 sandbox 检查
    ↓
异步执行
    ↓
得到 FunctionCallOutput
```

Codex 的 turn loop 会把工具 future 加入有序异步队列，因此多个允许并行的工具可以在模型流尚未完全结束时执行。等需要继续模型推理时，再收集相应结果并记录到 conversation history。源码明确把“模型 function call → 执行工具 → 将输出送入下一次 sampling”作为核心 turn 循环。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/session/turn.rs))

---

# 九、工具结果如何回填

Claude Code 的 Anthropic 格式：

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "tool_use",
      "id": "toolu_01"
    }
  ]
}
```

然后：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01"
    }
  ]
}
```

Codex 的 Responses 格式通常是：

```json
{
  "type": "function_call",
  "name": "shell_command",
  "arguments": "{\"command\":\"cargo test\"}",
  "call_id": "call_01"
}
```

然后：

```json
{
  "type": "function_call_output",
  "call_id": "call_01",
  "output": "test result..."
}
```

两者的共同点：

```text
都需要一个 ID 配对
都要等参数完整后执行
都由 Harness 实际执行工具
都把结果加入历史
都需要下一次模型 sampling 才能让模型看到结果
都支持并行工具调用
```

区别是：

| Claude Code | Codex |
|---|---|
| assistant `tool_use` block | `FunctionCall` ResponseItem |
| user `tool_result` block | `FunctionCallOutput` ResponseItem |
| 结果包装在 user message 中 | 结果本身就是独立 input item |
| `tool_use_id` 配对 | `call_id` 配对 |

Codex 还支持其他对应形式，例如：

```text
CustomToolCall
CustomToolCallOutput

ToolSearchCall
ToolSearchOutput

LocalShellCall
```

因此它的调用协议比单纯 function calling 更泛化。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client_common.rs))

---

# 十、一次完整工具循环

可以把 Codex 核心循环写成：

```rust
loop {
    let input = conversation_history.for_prompt();

    let stream = model.respond(
        instructions,
        input,
        tools,
    );

    for event in stream {
        match event {
            TextDelta(text) => show_to_user(text),

            ToolArgumentsDelta(delta) =>
                accumulate_or_display(delta),

            OutputItemDone(FunctionCall(call)) =>
                start_tool_async(call),

            _ => {}
        }
    }

    let outputs = await_all_required_tools();

    for output in outputs {
        conversation_history.push(
            FunctionCallOutput {
                call_id: output.call_id,
                output: output.content,
            }
        );
    }

    if outputs.is_empty() && model_finished_normally {
        break;
    }

    // 再次 sampling
}
```

如果 WebSocket 增量条件成立，第二次 `model.respond()` 在网络上可以简化成：

```text
previous_response_id
+ 新的 FunctionCallOutput items
```

---

# 十一、Codex 的 compact 是什么

Codex 也有完整的上下文压缩，而且有本地和 API 路径。

## 1. 完整会话 compact

当上下文接近模型限制，或者用户主动触发 compact 时，Codex 会把旧 active history 转换成更短的 replacement history。

当前代码支持调用 Responses compact endpoint：

```text
POST /responses/compact
```

输入当前会话条目，返回一组新的压缩后 `ResponseItem`。

压缩结果不是简单字符串截断，而是会话的替代历史：

```text
旧 input:
    context
    U1
    A1
    function call
    大量 output
    U2
    A2
    ...

压缩后:
    compacted summary/replacement items
    必要的近期上下文
    当前任务状态
```

Codex 会把它用于后续活动历史。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

Rollout 中还会记录类似：

```json
{
  "type": "compacted",
  "payload": {
    "message": "压缩摘要……",
    "replacement_history": [...]
  }
}
```

因此恢复 thread 时，Codex 能知道旧历史已经被什么 active history 替代，而不是把所有旧条目再次放回上下文。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/recorder_tests.rs?utm_source=chatgpt.com))

Codex app-server 也公开了：

```text
thread/compact/start
```

并会发送 context compaction 生命周期事件。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md))

---

## 2. Pre-turn compact 和 mid-turn compact

Codex 可以在两种时候 compact。

### 用户 turn 开始前

在加入新用户输入前，发现原历史已经接近窗口上限：

```text
compact existing history
→ 再加入本轮 context 和 U2
→ 调用模型
```

### 一个 turn 的工具循环中间

例如已经执行很多工具后，模型还要求继续，但下一次 sampling 会超限：

```text
U1
→ 工具 1
→ 工具 2
→ 工具 3
→ 上下文过长
→ compact
→ 继续当前 U1 turn
```

源码的 `run_turn` 同时处理了 turn 开始前的 compact，以及需要 follow-up 时的中途自动 compact。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/session/turn.rs))

---

## 3. Tool output 截断与 full compact 不是同一回事

Codex 对工具结果也有独立的 truncation policy。

例如 shell 返回几十万字符：

```text
完整 shell output
```

可能在进入长期 active history 前被按 token 或字节预算截断、格式化，保留重要头尾或限制长度。

这和 full compact 的区别是：

```text
Tool-output truncation
= 缩短某一个工具结果

Conversation compaction
= 重写整段旧会话为 replacement history
```

Claude Code 常见的“超大工具结果保存到文件，只放路径和预览”的机制更显式；Codex 当前核心抽象更偏向每种工具根据 `TruncationPolicy` 和模型预算格式化输出，再配合整体 conversation compact。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/compact.rs?utm_source=chatgpt.com))

---

# 十二、AGENTS.md 在 Codex 中处于哪里

Codex 的基础身份和核心规则进入：

```text
instructions: String
```

而项目指令、工作区上下文、AGENTS.md 等更接近：

```text
input[] 中的开发者/上下文条目
```

不要把：

```text
AGENTS.md
```

直接等同于顶层：

```text
instructions
```

Codex 会按层级查找全局和项目范围的 `AGENTS.md`，加载为用户项目指令，并把相应上下文记录到 thread 中。([OpenAI开发者](https://developers.openai.com/codex/guides/agents-md?utm_source=chatgpt.com))

因此 high-level 可以画成：

```text
instructions
└── Codex 基础行为和模型指令

input[]
├── developer/context items
│   ├── AGENTS.md
│   ├── cwd
│   ├── sandbox/approval policy
│   ├── environment/context changes
│   └── Skill instructions
├── user messages
├── assistant messages
├── function calls
├── function outputs
├── reasoning items
└── compact replacement items

tools[]
├── built-in tools
├── MCP tools
└── dynamic/plugin tools
```

---

# 十三、Tool、MCP、Skill 在 Codex 中怎么区分

## Tool

Tool 是模型可以直接生成调用参数的能力。

模型可见部分：

```text
name
description
parameter schema
```

运行时部分：

```text
实际执行器
权限检查
sandbox
并发策略
结果格式化
```

例如：

```text
shell_command
apply_patch
plan/update tool
dynamic tool
```

调用方式：

```text
FunctionCall
→ Codex ToolRouter
→ 执行
→ FunctionCallOutput
```

---

## MCP

MCP 是外部工具的供应和通信协议。

例如一个 GitHub MCP server 向 Codex 注册：

```text
get_issue
list_pull_requests
create_comment
```

这些工具最终仍会出现在 Codex 的 `tools[]` 里。

从模型视角：

```text
MCP tool 和 built-in tool
都是可调用 ToolSpec
```

区别在执行后端：

```text
Built-in Tool
→ Codex 本进程或内置执行环境

MCP Tool
→ MCP client
→ stdio / HTTP
→ 外部 MCP server
→ 外部系统
```

结果最终同样转换成：

```text
FunctionCallOutput(call_id, output)
```

Codex 官方文档支持通过用户级或项目级配置注册 MCP server，并让这些工具在 CLI 中供模型调用。([OpenAI开发者](https://developers.openai.com/codex/mcp?utm_source=chatgpt.com))

---

## Skill

Skill 不是一个底层执行函数。

它是：

```text
任务说明
操作流程
领域知识
建议使用的工具
附带脚本和资源
```

例如：

```text
代码审查 Skill
├── 先检查 diff
├── 再检查测试覆盖
├── 检查安全风险
├── 使用 shell_command
└── 最后按特定格式报告
```

Codex 可以由用户显式选择 Skill，也可以根据 Skill 描述隐式选中。选中后，其指令作为 injection items 记录到 conversation，再由模型调用实际工具。([OpenAI开发者](https://developers.openai.com/codex/skills?utm_source=chatgpt.com))

所以：

```text
Tool
= 实际能做什么

MCP
= 外部能力如何注册和通信

Skill
= 应该如何组织能力完成一类任务
```

Codex 还有 Plugin/App 层，可以把 Skill、MCP、连接器或其他能力打包分发。([OpenAI开发者](https://developers.openai.com/codex/concepts/customization?utm_source=chatgpt.com))

---

# 十四、Codex 与 Claude Code 的关键对比

| 维度 | Claude Code | Codex CLI |
|---|---|---|
| API | Anthropic Messages | OpenAI Responses |
| 顶层系统指令 | `system[]` | `instructions: String` |
| 历史 | `messages[]` | `input: ResponseItem[]` |
| 工具定义 | `tools[]` | `tools[]` |
| 工具调用 | assistant `tool_use` | `FunctionCall` item |
| 工具结果 | user `tool_result` | `FunctionCallOutput` item |
| 配对字段 | `tool_use_id` | `call_id` |
| 本地完整会话 | session JSONL | rollout JSONL |
| 本地 SQL | 通常不是核心设计 | SQLite thread/state 索引 |
| 用户输入历史 | transcript 内 | 另有 `history.jsonl` |
| 网络调用 | 通常发送完整 active messages | HTTP 全量；同一 turn 的 WebSocket 可增量 |
| 服务端续接 | prompt caching 为主 | prompt cache + turn 内 `previous_response_id` |
| Compact | 摘要替换旧历史 | compact endpoint/本地摘要生成 replacement history |

---

# 最终心智模型

把当前 Codex CLI 看成下面这个系统最准确：

```text
用户输入
   │
   ▼
Thread 内存历史
ConversationHistory<ResponseItem>
   │
   ├── 持久化事件 ──────► rollout JSONL
   │
   ├── 元数据/索引 ─────► SQLite
   │
   └── 用户输入召回 ─────► history.jsonl
   │
   ▼
构造 Prompt
├── instructions
├── input[]
└── tools[]
   │
   ▼
Responses API stream
   │
   ├── 文本/推理 delta → UI
   ├── 完整 FunctionCall → 异步执行 Tool
   └── response completion
           │
           ▼
FunctionCallOutput
           │
           ├── 写入活动历史
           ├── 写入 rollout
           └── 下一次 sampling
                   │
                   ├── HTTP：完整 active input
                   └── WebSocket 同一 turn：
                       previous_response_id + delta
```

一句话归纳：

> **Codex 在本地以 rollout JSONL 保存完整会话事件，以 SQLite 管理线程元数据和索引，在内存中维护 active `ResponseItem` 历史；每次模型调用逻辑上重新构造 `instructions + input[] + tools[]`。普通 HTTP 会发送完整 active input，而同一个用户 turn 内的 WebSocket 工具循环可以通过 `previous_response_id` 只发送新增的 function output 等条目。**

---

# you asked

message time: 2026-07-11 19:51:24

这样不是会破坏服务端的缓存kvCache吗？还有就是具体的是以前几轮呢？以及这样做不会丢失信息吗？怎么保证不丢失信息呢？

---

# chatgpt response

我去核对 `microCompact.ts` 里的触发阈值、保留窗口和缓存稳定性处理，重点回答“会不会打坏 KV cache、到底清几轮、信息如何兜底”。

你这个质疑是对的：

> **如果客户端把历史中的 tool result 文本直接改成 `[Old tool result content cleared]`，普通 prompt cache 从修改点以后确实会失效。**

Claude Code 当前源码正是因为意识到这一点，才把 microcompact 分成了“热缓存”和“冷缓存”两条路径。

先说明术语：我们口头说 KV cache，但 Anthropic API 对外提供的抽象是 **prompt cache**。底层是否直接保存标准 Transformer KV 张量属于服务端实现细节。

# 1. 直接修改历史，确实会破坏缓存

原请求：

```text
Tools
System
U1
A1: tool_use(Read)
U: tool_result("完整文件内容")
A2
U2
```

下一次把历史改成：

```text
Tools
System
U1
A1: tool_use(Read)
U: tool_result("[Old tool result content cleared]")
A2
U2
```

普通 prompt cache 是前缀匹配：

```text
tools → system → messages
```

因此匹配到 tool result 之前仍然相同，但从被修改的 tool result 开始，后面的累计前缀哈希都变了。后续 `A2、U2` 对应的旧缓存也无法继续直接命中。Anthropic 的公开 prompt caching 文档明确说明，更改 cache breakpoint 之前的内容，会产生不同的缓存前缀。([Claude Platform Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching?utm_source=chatgpt.com))

所以最朴素的 microcompact：

```ts
block.content = "[Old tool result content cleared]"
```

确实是：

```text
节省上下文
但破坏修改位置之后的旧缓存
```

# 2. Claude Code 现在如何避免这个问题

## 路径 A：缓存还是热的——使用 cached microcompact

较新的 Claude Code 源码有一个专门的 cached microcompact 路径。源码注释明确写着：

```text
uses cache editing API to remove tool results
without invalidating the cached prefix
```

它的关键点是：

```text
不修改本地 messages
不把旧 tool result 直接替换成占位符
而是向 API 发送 cache_reference / cache_edits 类的编辑信息
```

源码还会把编辑块固定在原来的 user-message 位置，并在后续请求中重复发送这些 pinned edits，以维持缓存结构。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

抽象上是：

```text
本地完整历史：

tool_result("5000 行输出")
        │
        │ 保持不变
        ▼
发送额外 cache edit：

delete cache_reference=toolu_123
        │
        ▼
服务端缓存视图：

tool_result 内容被删除
但其余缓存前缀尽量保留
```

执行之后，API 会返回：

```text
cache_deleted_input_tokens
```

Claude Code 用这个服务端报告值计算这次实际删除了多少缓存 token，而不是只相信客户端估算。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

不过要注意：这看起来是 Claude Code 内部、feature-gated 的缓存编辑能力。公开的 Anthropic Context Editing 文档说明，常规 tool-result clearing 会使被清理位置后的缓存失效。因此不能认为所有普通 Messages API 客户端都能获得 Claude Code 内部 cached microcompact 的效果。([Claude Platform](https://platform.claude.com/docs/en/build-with-claude/context-editing?utm_source=chatgpt.com))

## 路径 B：缓存已经冷了——直接清理内容

另一个是 time-based microcompact。

源码逻辑是：

```text
距离最后一次 assistant 消息很久
        ↓
服务端 prompt cache 很可能已经过期
        ↓
反正下一次也要重算完整前缀
        ↓
先把旧 tool result 清掉
        ↓
减少这次需要重新处理的输入
```

源码注释直接解释：

```text
the server cache has expired
and the full prefix will be rewritten regardless
```

因此这条路径确实会直接把旧内容替换成：

```text
[Old tool result content cleared]
```

但它选择在缓存已经被判断为冷的时候做，所以不再牺牲一份原本可用的热缓存。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

默认的时间配置是：

```ts
{
  enabled: false,
  gapThresholdMinutes: 60,
  keepRecent: 5,
}
```

即默认关闭；若实验配置启用，默认思路是间隔达到 60 分钟后，保留最近 5 个可清理的 tool results。这个配置可由 GrowthBook 远程实验覆盖。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/timeBasedMCConfig.ts))

所以整体策略是：

```text
缓存热：
    用 cache edit 精确删除
    尽量保住现有缓存

缓存冷：
    直接修改 prompt
    因为旧缓存本来也不能用了

不支持 cached microcompact：
    当前代码不再走旧的普通 microcompact
    主要交给 autocompact 处理
```

源码明确写明旧的 legacy microcompact 路径已移除；如果 cached microcompact 不可用，通常这一层不清理，改由 autocompact 应对上下文压力。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

# 3. “以前几轮”到底是多少轮

**不是按用户轮次计算。**

它不是：

```text
保留最近 3 轮 U/A
删除 3 轮以前的结果
```

而是按：

```text
可清理的 tool-result 数量
```

进行 FIFO 管理。

假设历史是：

```text
Turn 1:
  Read result #1
  Grep result #2
  Bash result #3

Turn 2:
  Read result #4

Turn 3:
  Read result #5
  Bash result #6
  Bash result #7
```

若 `keepRecent = 5`，保留的是：

```text
#3 #4 #5 #6 #7
```

清掉：

```text
#1 #2
```

这可能只涉及一两个用户 turn，也可能跨很多 turn。**“5”是五个可压缩工具结果，不是五轮对话。**

## Cached microcompact 的规则

从调用代码可以确定它使用两个动态参数：

```text
triggerThreshold
keepRecent
```

大致算法是：

```ts
activeResults = 尚未删除的可压缩工具结果

if (activeResults.length <= triggerThreshold) {
  不处理
} else {
  删除最旧结果
  直到只剩 keepRecent 个
}
```

但该配置来自运行时 GrowthBook 实验，公共仓库没有给出一个对所有用户永远有效的固定值。因此不能严谨地断言你当前安装版本一定是“超过 10 个、保留 5 个”。源码只明确表明这是 count-based 动态配置，并在日志里记录实际 `triggerThreshold` 与 `keepRecent`。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

## Time-based microcompact 的规则

这条路径的公开默认值比较明确：

```text
间隔阈值：60 分钟
保留：最近 5 个 compactable tool results
清理：更老的 compactable results
```

并且代码强制至少保留最后一个：

```ts
const keepRecent = Math.max(1, config.keepRecent)
```

避免把全部工作上下文都删除。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

# 4. 它会不会丢失信息

**会。至少从模型当前可见上下文的角度说，会发生信息丢失。**

这不是无损压缩。

例如：

```text
原结果：
npm test 输出 30,000 tokens，
其中第 18,532 行有一个关键错误堆栈

清理后：
[Old tool result content cleared]
```

模型此时无法凭空知道原来的第 18,532 行。

所以不能说 Claude Code “保证信息不丢失”。更准确的是：

> 它通过多层防护降低丢失重要信息的概率，并尽量让丢失的信息可以重新获取。

# 5. 它用什么方式降低信息损失

## 第一层：只清理 allowlist 中的工具

当前 compactable 工具包括：

```text
FileRead
Shell
Grep
Glob
WebSearch
WebFetch
FileEdit
FileWrite
```

也就是优先选择通常可重建或价值较短暂的结果。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

例如：

```text
Read 结果     → 可以重新 Read
Grep 结果     → 可以重新 Grep
Glob 结果     → 可以重新 Glob
WebFetch      → 通常可以重新抓取
Edit/Write    → 输出往往只是修改成功确认
```

没有在 allowlist 中的工具结果不会被这套 microcompact 自动清理。

但“可重建”也不是绝对的：

- 文件后来可能已经改变；
- shell 命令可能有副作用；
- 网络页面可能更新；
- 临时进程输出可能无法复现。

因此仍是风险控制，而不是数学上的无损保证。

## 第二层：保留最近 N 个结果

最近的工具结果通常最可能与当前任务直接相关，所以它采取：

```text
最旧先清
最近保留
```

并至少保留一个结果。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

## 第三层：保留调用结构

即使正文被清掉，通常仍保留：

```text
assistant tool_use
├── tool name
├── tool input
└── tool_use_id

user tool_result
├── 对应关系
└── 占位内容
```

例如：

```text
assistant:
  Bash(command="npm test")

user:
  tool_result:
    [Old tool result content cleared]
```

模型仍知道：

- 以前运行过 `npm test`；
- 当时运行的准确命令；
- 该结果对应哪个调用；
- 这件事发生在会话的什么位置。

它不知道的是完整输出正文。

## 第四层：提前让模型记下重要结论

Claude Code 会在 system prompt 中告诉模型：

```text
旧工具结果可能被自动清除；
处理工具结果时，把以后可能需要的重要信息写入回复。
```

源码对应的指导内容是：

> “When working with tool results, write down any important information you might need later in your response…”

同时还会告诉模型最近多少个结果始终会保留。([深潜克劳德代码](https://deep-dive-claude-code.vercel.app/source/prompts))

因此理想流程是：

```text
Tool result:
  30,000-token test log

Assistant 在结果仍可见时总结：
  - 42 个测试通过
  - auth_refresh_test 失败
  - 根因是 token expiration 被错误解析
  - 堆栈位于 src/auth/token.ts:91

后来原始日志被清理：
  [Old tool result content cleared]

但 assistant 的文字总结还留在历史中
```

这是最重要的语义兜底机制。

## 第五层：需要时重新调用工具

模型看到旧结果已清理，可以重新：

```text
Read
Grep
Bash
WebFetch
```

重新获得当前数据。

但它可能不知道自己“漏掉了某个埋在旧输出深处的重要细节”，所以这个兜底也不是绝对可靠。

## 第六层：缓存路径中本地历史不变

在 cached microcompact 路径里，源码明确表示：

```text
Does NOT modify local message content
```

也就是说：

```text
本地 canonical history：
完整 tool result 仍在

服务端模型有效缓存视图：
旧 tool result 被清除
```

这样做有两个优点：

1. 本地恢复、调试和 transcript 仍然可以保留完整事实；
2. 缓存编辑失败或状态重建时，本地仍有原始记录。

但本地保存完整内容，不代表模型会自动重新看见它；Harness 仍需显式重新注入或重新执行工具。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

# 6. 它真正“保证”的是什么

Claude Code 无法保证：

```text
所有历史细节永不丢失
```

它主要保证的是：

### 协议结构不坏

`tool_use` 和 `tool_result` 的配对关系还在，不会产生非法消息序列。

### 最近工作集还在

保留最近 `keepRecent` 个工具结果，至少一个。

### 关键事实有机会被提升

模型被要求在原始结果仍可见时，把重要结论写入 assistant 消息。

### 大部分被删除内容可重新获取

优先删除 Read、Grep、Glob、Shell 等结果。

### 本地事实源尽可能保留

尤其 cached microcompact 路径不修改本地 message 内容。

它不保证：

```text
旧日志中的每一个细节都仍在模型上下文中
```

# 7. 最准确的 high-level 理解

```text
正常阶段：

Local history:
  full tool results

Server prompt cache:
  full tool results

Model context:
  full tool results
```

缓存仍热并触发 cached microcompact：

```text
Local history:
  full tool results

Server cached view:
  selected old results deleted

Model context:
  recent results + summaries + cleared history structure
```

缓存已冷并触发 time-based microcompact：

```text
Local/current prompt projection:
  old results replaced with placeholders

Server:
  本来就需要重新计算 prompt

Model context:
  recent results + placeholders
```

所以你的三个问题可以直接回答为：

1. **会破坏 cache 吗？**  
   直接修改历史会；所以热缓存路径使用专门 cache editing。冷缓存路径则等缓存已经过期才直接修改。

2. **清理以前几轮？**  
   不按轮次，而按 compactable tool-result 数量。时间路径默认保留最近 5 个；缓存路径的阈值和保留数是动态配置，无法仅从公共仓库确定你实际运行时的值。

3. **会不会丢信息？**  
   会丢失模型对旧原始输出正文的直接访问。它通过 allowlist、保留最近结果、保留调用结构、要求模型提前总结、可重新执行工具和保留本地记录来降低风险，但不是无损保证。

---

# you asked

message time: 2026-07-11 20:09:42

instructions:
    Codex 基础系统指令

input:
    初始开发者/项目上下文
    U1
    A1
    U2

tools:
    shell_command
    apply_patch
    MCP tools
    dynamic tools



-----
每次都是tools放到最后吗？那会不会影响到服务端的LLM kv缓存啥的啊？

---

# chatgpt response

我核对一下 Codex 当前请求序列和 Responses API 的缓存键规则，重点确认：`tools[]` 虽然在 JSON 里“写在后面”，但服务端是不是按这个物理字段顺序做 KV/prompt cache。

不是。你看到的：

```text
instructions
input
tools
```

只是为了讲解方便的 **high-level 分组顺序**，不表示模型实际按“先读 instructions，再读 input，最后读 tools”这种线性顺序处理，也不表示 `tools` 必须位于 JSON 最后。

## 1. JSON 字段顺序没有这个语义

标准 Responses API 请求大致是：

```json
{
  "model": "...",
  "instructions": "...",
  "input": [...],
  "tools": [...]
}
```

即便客户端改成：

```json
{
  "tools": [...],
  "input": [...],
  "instructions": "...",
  "model": "..."
}
```

作为 JSON object，其语义仍然相同。服务端会按 API schema 解析字段，再转换成模型内部使用的 prompt 表示；它不会因为 `tools` 在 HTTP JSON 末尾，就简单把工具 token 拼在整段对话最后。

所以不要把：

```text
JSON 字段排列
```

理解成：

```text
模型 token 的严格排列
```

Codex 源码构造 `ResponsesApiRequest` 时，Rust 结构体里确实按 `model → instructions → input → tools` 填字段，但这只是请求结构。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

---

# 2. 更准确的 high-level 模型

应该画成并列的三个输入域：

```text
                 Responses request
┌──────────────────────────────────────────┐
│ instructions                            │
│   Codex 的基础行为指令                   │
│                                          │
│ input[]                                  │
│   项目上下文、U1、A1、tool call/output… │
│                                          │
│ tools[]                                  │
│   shell_command、apply_patch、MCP…       │
└──────────────────────────────────────────┘
                     │
                     ▼
           服务端编译为模型上下文
```

或者更抽象：

```text
ModelContext =
    Policy/instructions
  + Available capabilities
  + Conversation state
```

其中：

```text
Policy/instructions      ← instructions
Available capabilities  ← tools
Conversation state       ← input[]
```

这三者在逻辑上是并列组件，不需要讨论谁“放在最后”。

---

# 3. 那 tools 会影响 prompt/KV cache 吗？

**会。**

OpenAI 官方文档说明，Prompt Caching 依赖精确的 prompt prefix 匹配，而且不仅文本要一致，图片和工具定义也必须在请求间保持一致。([OpenAI开发者](https://developers.openai.com/api/docs/guides/prompt-caching))

假设连续两次请求：

```text
Request 1
instructions = I
tools        = T
input        = [U1]

Request 2
instructions = I
tools        = T
input        = [U1, A1, U2]
```

因为：

```text
I 相同
T 相同
旧 input 前缀相同
```

服务端可以复用大量缓存。

抽象为：

```text
固定部分：
[I][T][U1][A1]
             ↑ 可缓存前缀

新增部分：
[U2]
```

这里即使 API JSON 中 `tools` 字段显示在 `input` 后面，也不影响服务端对工具和上下文建立稳定的内部缓存表示。

---

# 4. 工具定义不变时，反而很适合缓存

工具 schema 往往很长：

```json
{
  "name": "shell_command",
  "description": "Run shell commands...",
  "parameters": {
    "...": "..."
  }
}
```

如果每一轮都保持完全相同：

```text
Turn 1: tools = [shell, apply_patch, update_plan]
Turn 2: tools = [shell, apply_patch, update_plan]
Turn 3: tools = [shell, apply_patch, update_plan]
```

这些重复工具定义正是适合缓存的稳定内容。

官方建议把静态内容保持稳定，把变化内容放在后面；同一原则也适用于工具定义。([OpenAI开发者](https://developers.openai.com/api/docs/guides/prompt-caching))

---

# 5. 什么情况下 tools 会破坏缓存？

当工具集合发生变化时。

例如：

```text
Request 1 tools:
[shell_command, apply_patch]

Request 2 tools:
[shell_command, apply_patch, mcp__github__get_issue]
```

或者工具名称没变，但 schema 发生变化：

```text
旧 schema:
timeout: integer

新 schema:
timeout_ms: integer
```

又或者工具顺序改变：

```text
旧：
[A, B, C]

新：
[B, A, C]
```

因为 prompt caching 是精确匹配，工具定义或顺序发生变化都可能降低缓存命中。稳定的 `prompt_cache_key` 只能帮助请求被路由到更有可能持有相关缓存的机器，**不能让不同的 prompt 强行视为相同**。([OpenAI开发者](https://developers.openai.com/api/docs/guides/prompt-caching))

因此：

```text
相同 prompt_cache_key
+ tools 不同
≠ 缓存一定命中
```

---

# 6. Codex 如何处理这一点

Codex 默认使用 thread ID 作为稳定的 `prompt_cache_key`：

```rust
fn prompt_cache_key(&self) -> String {
    self.prompt_cache_key_override
        .clone()
        .unwrap_or_else(|| self.state.thread_id.to_string())
}
```

也就是同一个 thread 的多轮请求通常使用同一个路由键。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

不过这个 key 只是：

```text
“请尽量把这个 thread 的请求路由到相同缓存区域”
```

真正是否命中，仍取决于：

```text
instructions 是否一致
tools 是否一致
input 旧前缀是否一致
模型和相关配置是否一致
```

---

# 7. WebSocket 增量续接对 tools 更严格

Codex 同一用户 turn 内可以使用：

```text
previous_response_id + 新增 input items
```

但前提是请求的其他重要属性没有变化。

当前源码在判断是否可以复用上一响应时，明确比较：

```rust
previous_instructions == current_instructions
&& previous_tools == current_tools
&& previous_tool_choice == current_tool_choice
&& previous_parallel_tool_calls == current_parallel_tool_calls
&& previous_reasoning == current_reasoning
&& previous_prompt_cache_key == current_prompt_cache_key
...
```

也就是说：

```text
tools 完全相同
    ↓
可继续 previous_response_id 增量链

tools 变化
    ↓
不能把它当成单纯 input append
    ↓
回退为完整请求
```

([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

例如：

```text
Sampling 1:
instructions = I
tools = T
input = [U1]

Sampling 2:
instructions = I
tools = T
input = [U1, function_call, function_output]
```

可以增量：

```text
previous_response_id = resp_1
input = [function_output]
```

但如果 Sampling 2 临时新增了一个 MCP 工具：

```text
tools = T + [mcp_new_tool]
```

那么它不再是“只追加 input”，Codex 就不能使用同样的增量复用路径。

---

# 8. 一个特殊实现：Responses Lite

标准 Responses 模式中：

```text
instructions → 顶层字段
tools        → 顶层字段
input        → 顶层字段
```

但 Codex 的 `responses_lite` 路径甚至会把工具定义转换成一个 `AdditionalTools` developer item，插到 `input` 的最前面：

```rust
let mut prefix = vec![
    ResponseItem::AdditionalTools {
        role: "developer",
        tools,
        ...
    }
];

prefix.push(developer instructions);
input.splice(0..0, prefix);
```

于是它的逻辑输入更像：

```text
input[]
├── developer: AdditionalTools
├── developer: base instructions
├── project context
├── U1
├── A1
└── U2
```

([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

这进一步说明：

> “tools 在 JSON 最后”不是一个可靠的模型心智框架；不同传输模式可以用不同方式编码工具，但服务端协议仍知道它们是工具能力定义。

---

# 9. 你可以这样理解缓存

## 不要这样看

```text
[instructions][input][tools]
                          ↑ tools 每次在最后
```

这会让人误以为每次追加 U2 后，tools 的位置被向后移动：

```text
[I][U1][A1][Tools]

[I][U1][A1][U2][Tools]
```

如果内部真是这种简单字符串拼接，确实不利于前缀缓存。

## 应该这样看

```text
Request identity/configuration
├── model
├── instructions
├── tools
├── reasoning settings
└── cache key

Conversation sequence
└── input[]
    ├── U1
    ├── A1
    └── U2
```

服务端将稳定配置和不断扩展的 conversation items 按固定协议编译：

```text
Stable request context:
[instructions][tool definitions][稳定历史……]

Changing suffix:
[新 user/tool output items]
```

具体的内部 token 序列是 OpenAI 服务端实现细节，官方没有承诺一个可由 JSON 字段顺序推导的排列；能确定的是，**工具定义属于缓存匹配内容，工具完全一致时可以复用，工具变化时可能造成缓存失配。** ([OpenAI开发者](https://developers.openai.com/api/docs/guides/prompt-caching))

---

## 最终结论

```text
tools[] 出现在 JSON 的最后
≠ 工具 token 一定放在模型上下文最后
≠ 每轮都会破坏 KV cache
```

真正影响缓存的是：

```text
instructions 是否稳定
tools 的名称、描述、schema 和顺序是否稳定
input 的旧前缀是否稳定
model/reasoning 等请求属性是否稳定
prompt_cache_key 是否稳定
```

Codex 的策略是：

```text
同一 thread：
使用稳定的 thread_id 作为 prompt_cache_key

同一 turn 的增量调用：
只有 instructions/tools 等完全相同时，
才使用 previous_response_id + 新增 items

工具发生变化：
回退完整请求，并重新建立相应缓存
```

所以在正常情况下，固定的 built-in tools 不但不会不断破坏缓存，反而可以作为一个长期稳定、可缓存的公共前缀；真正容易导致缓存重建的是动态加载、删除或修改 MCP/dynamic tool schema。

---

# you asked

message time: 2026-07-11 20:17:37

microcompact   →  只清理 tool result 内容
context collapse → 消息区间折叠为 LLM 摘要
autocompact   →  批量消息压缩

-----介绍一下Claude的这三种compact，以及问一下codex里面也有类似的吗？

---

# chatgpt response

我会分别核对 Claude Code 源码里这三条路径的触发条件、输入输出和是否调用额外 LLM，再对照 Codex 当前源码看有没有一一对应的机制。

你这三个概括作为 high-level 基本成立，但要补一个重要限定：

> `microcompact` 和 `autocompact` 在公开还原源码里能看到较完整实现；`context collapse` 属于内部实验能力，`Rito-w/ClaudeCode` 的公开构建里相关函数被裁成了 stub，不能像前两者一样逐行验证全部算法。

可以先把它们理解成三个不同粒度：

```text
microcompact
单个旧工具结果级别
        ↓
context collapse
若干连续消息区间级别
        ↓
autocompact
整个活动会话窗口级别
```

# 一、microcompact：清理旧 tool result

## 它处理什么

它不总结用户消息，也不总结 assistant 的自然语言回答，主要处理旧的：

```text
assistant: tool_use
user: tool_result
```

例如原历史：

```text
A: tool_use Read(src/auth.ts)
U: tool_result "几千行文件内容……"

A: tool_use Bash(npm test)
U: tool_result "数万行测试日志……"
```

microcompact 后可能变为：

```text
A: tool_use Read(src/auth.ts)
U: tool_result "[Old tool result content cleared]"

A: tool_use Bash(npm test)
U: tool_result "最近的测试日志仍保留"
```

被清理后依然保留：

```text
工具名称
工具参数
tool_use_id
调用顺序
tool_use / tool_result 配对关系
```

被移除的是旧结果的正文。

当前源码只把一组通常可重新执行的工具列为 compactable，例如文件读取、Shell、Grep、Glob、WebSearch、WebFetch、Edit 和 Write。它不是按“几轮用户对话”处理，而是按可清理的工具结果数量及新旧顺序处理。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/compact/microCompact.ts))

## 它调用 LLM 吗

**不调用。**

这是确定性的结构变换：

```text
找到旧 tool_result
→ 删除正文或发起 cache edit
→ 保留调用骨架
```

所以它便宜、快速，但不是语义无损的。

## 它有两条实现路径

### Cached microcompact

热缓存仍然存在时，不直接重写本地消息，而是发送缓存编辑信息，要求服务端从缓存视图中删除指定旧工具结果，并把编辑固定在原来的消息位置，以便后续继续复用缓存。源码中有 pending、pinned cache edits 以及已删除 token 的跟踪状态。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/compact/microCompact.ts))

### Time-based microcompact

如果长时间没有交互、服务端缓存大概率已经冷了，就直接把旧结果改成：

```text
[Old tool result content cleared]
```

此时即使改变历史也不太可惜，因为原缓存本来可能就需要重建。

## 它的目标

```text
减少大量 Read / Bash / Grep 输出占用
保持消息和工具协议合法
尽量不动普通对话
尽量不触发昂贵的 LLM 摘要
```

它的缺点也很直接：旧输出正文对模型不再可见。Claude Code 只能依赖此前 assistant 已经记下的重要结论，或者重新执行工具。

---

# 二、context collapse：局部消息区间折叠

你写的：

```text
context collapse → 消息区间折叠为 LLM 摘要
```

作为架构理解是对的。

它想解决 microcompact 和 full compact 之间的空档：

```text
microcompact 太弱：
只能清工具输出，普通消息仍然持续增长

autocompact 太重：
一下重写整个活动历史，细节损失和缓存震荡都比较大
```

因此 context collapse 的思路是：

```text
长会话
├── 早期区间 A
├── 中期区间 B
├── 近期活动区间 C
└── 当前消息 D

将 A 或 B 这样的连续区间
交给专门的 context agent 总结

结果：
├── Summary(A)
├── Summary(B)
├── 原始近期区间 C
└── 当前消息 D
```

## 与 autocompact 的关键区别

autocompact 更像：

```text
[大部分旧历史] → 一份全局摘要
```

context collapse 更像：

```text
[局部 span 1] → summary 1
[局部 span 2] → summary 2
近期消息保持原样
```

因此它可以逐段、渐进地回收空间，而不是每次都把整个会话压成一份越来越长的总摘要。

## staged 和 committed

从暴露出来的接口和源码注释看，它至少区分：

```text
staged spans
collapsed spans
```

high-level 可以理解成：

1. Harness 识别适合折叠的旧消息区间。
2. 独立的上下文 agent 为这些区间生成摘要。
3. 摘要先进入 staged 状态。
4. 当上下文压力达到一定程度，再把原区间正式替换为摘要。
5. 最近消息继续保持原文。

`autoCompact.ts` 中的注释还透露，context collapse 模式自己负责上下文水位：约 90% 时启动 commit 流程，约 95% 时进入会阻塞主流程的紧急生成阶段；启用后会主动禁止普通 autocompact，避免两套机制竞争并让 autocompact 把 context collapse 正准备保留的细粒度上下文全部重写。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/compact/autoCompact.ts))

## 但这里必须标注证据边界

公开的 `Rito-w/ClaudeCode` 当前版本中：

```ts
isContextCollapseEnabled() => false
applyCollapsesIfNeeded(messages) => 原样返回
resetContextCollapse() => 空实现
```

`operations.ts` 和 `persist.ts` 也只剩 stub。因此，“如何选区间、摘要 prompt 原文、区间重叠规则、失败恢复和准确阈值”等内部细节无法从这个公开仓库完整证明。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/contextCollapse/index.ts))

所以最严谨的说法是：

> Context collapse 是 Claude Code 内部实验性的、分区间渐进摘要机制；公开源码只暴露了调用边界、状态名称和部分触发注释，没有暴露完整实现。

---

# 三、autocompact：重建整个活动上下文

这是传统意义上最接近 `/compact` 的机制。

## 什么时候触发

Claude Code 会计算有效上下文窗口，并为 compact 摘要本身和下一次模型输出预留空间。

公开源码中的关键量包括：

```text
摘要输出最多预留：20,000 tokens
自动 compact 缓冲：13,000 tokens
```

大致是：

```text
effective window
= 模型 context window
- 摘要可能需要的输出空间

auto compact threshold
= effective window
- 13,000
```

达到阈值后，`autoCompactIfNeeded()` 调用 `compactConversation()`。用户也可以通过 `/compact` 手动执行。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/compact/autoCompact.ts))

## 它如何工作

它会额外调用一次 LLM：

```text
当前旧历史
+ 专门的 compact prompt
        ↓
摘要模型调用
        ↓
生成结构化会话摘要
```

摘要通常要求保留：

```text
用户目标和约束
完成过的工作
关键技术决策
修改过的文件
测试和命令结果
错误及解决方法
仍未完成的任务
当前正在进行到哪里
```

然后旧 active history 被替换成类似：

```text
CompactBoundary
SummaryMessage
重新注入的当前项目状态
重新注入的文件附件
计划状态
已调用的 Skill 信息
当前 MCP / deferred tool 信息
hook 输出
```

源码会在 compact 请求前剥离图片和文档正文，用 `[image]`、`[document]` 标记代替，以避免 compact 请求自身超出窗口；成功后则重新生成必要的文件、计划、Skill、MCP 和工具附件。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/compact/compact.ts))

## 它对 active messages 做了什么

原先：

```text
U1 A1
tool_use/result
U2 A2
tool_use/result
U3 A3
...
```

之后：

```text
CompactBoundary
User(meta): 会话摘要
当前项目附件
当前计划/Skill/MCP 状态
后续新消息
```

旧消息仍可能保存在本地 transcript 中，但下一次 API 的活动上下文主要使用摘要后的消息。

部分 compact 变体可以保留一段原始消息：

```text
摘要旧区间
+ 保留近期原始区间
```

源码中的 `buildPostCompactMessages()` 明确支持 `messagesToKeep`，顺序为：

```text
boundary
→ summaries
→ messagesToKeep
→ attachments
→ hooks
```

([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/compact/compact.ts))

## 如果 compact 请求自己太长

Claude Code 会按 API round 分组，从最旧端删除若干组再重试摘要。源码明确承认这是有损的最后兜底，用于避免用户永久卡在 `prompt too long`。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/compact/compact.ts))

## 对缓存的影响

autocompact 是一次明显的历史重写：

```text
旧前缀：
U1 A1 U2 A2 U3 A3 ...

新前缀：
CompactBoundary Summary Attachments ...
```

因此旧 message-prefix cache 基本无法继续按原样命中。它会以新的摘要历史建立新的缓存前缀。

---

# 四、三者放在一起看

| 机制 | 处理粒度 | 是否调用 LLM | 主要操作 | 信息损失 |
|---|---:|---:|---|---|
| microcompact | 单个旧 tool result | 否 | 删除工具输出正文 | 原始工具输出丢失 |
| context collapse | 连续消息区间/span | 是 | 局部区间替换为摘要 | 被折叠区间只剩摘要 |
| autocompact | 整个活动窗口的大部分历史 | 是 | 建立 compact boundary 和新会话摘要 | 损失最大，但释放空间最多 |

它们并不一定每次连续全部执行：

```text
正常情况下：
microcompact
→ 尽量延缓上下文增长

实验性 context-collapse 模式：
局部 spans 渐进折叠
→ 通常抑制普通 autocompact

没有 context collapse 或最终仍超限：
autocompact
→ 全局重建 active context
```

---

# 五、Codex 有类似机制吗？

有相似目标，但**不是完全一一对应**。

## 1. Codex 对应 microcompact 的是什么

最接近的是：

```text
FunctionCallOutput truncation
```

Codex 的 `ContextManager` 在把工具输出记录进活动历史时，就按照模型的 `TruncationPolicy` 截断：

```rust
record_items(...)
  → process_item(...)
  → truncate_function_output_payload(...)
```

普通 function output 和 custom tool output 都会经过这一处理。也就是说，Codex 倾向于在工具结果**第一次进入长期 history 时**就限制大小，而不是等待它变旧后，再遍历历史清空正文。([GitHub](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/context_manager/history.rs))

可以对比：

```text
Claude microcompact：
完整结果先进入历史
→ 以后变旧
→ 再清掉正文

Codex truncation：
工具结果刚进入 ContextManager
→ 立刻按预算截断
→ 后续历史一直保持该截断版本
```

Codex 还会在送给模型前：

```text
补齐缺失的 call output
移除孤立 output
在模型不支持图片时剥离工具图片
```

以维持协议结构。([GitHub](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/context_manager/history.rs))

所以结论是：

> Codex 有“单个工具输出压缩/截断”，但当前公开源码中没有看到与 Claude age-based microcompact 完全相同的“旧结果后来统一替换为 cleared 占位符”机制。

这种“首次写入时就稳定截断”的方法对 prompt cache 也更友好，因为它通常不会在数轮以后回头修改已经缓存过的历史内容。

---

## 2. Codex 有 context collapse 吗

### Codex CLI 客户端层

当前公开 Codex 源码中，没有发现与 Claude context collapse 完全对应的：

```text
选取多个任意旧消息区间
→ 分别生成多个摘要
→ staged
→ 按水位逐个 commit
```

它的主要 history 管理抽象是 `ContextManager`，支持 history replacement、rollback、world-state diff 和整体 compact，但不是 Claude 那种公开命名的 span-collapse 管线。([GitHub](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/context_manager/history.rs))

### Responses API 服务端层

OpenAI Responses API 现在有一个功能上比较接近的机制：

```json
"context_management": [
  {
    "type": "compaction",
    "compact_threshold": 200000
  }
]
```

超过阈值后，服务端可以在同一次 response stream 中自动产生一个 opaque compaction item，并在继续推理前裁剪上下文。下一轮只需保留最新 compaction item 之后的内容，或者继续使用 `previous_response_id`。([OpenAI开发者](https://developers.openai.com/api/docs/guides/compaction))

它和 Claude context collapse 的相似点是：

```text
不一定等整个用户 turn 完成
可以在长任务中间回收上下文
由一个压缩状态条目承接旧信息
```

但区别很大：

```text
Claude context collapse：
客户端 Harness 管理局部 span 摘要
可能存在多个 staged/collapsed spans
摘要结构对 Harness 可管理

Responses server-side compaction：
服务端生成 opaque compaction item
不是人类可读的局部 span 摘要
客户端不控制内部如何分段
```

因此它只能说是功能上接近，不能说实现等价。

---

## 3. Codex 对应 autocompact 的是什么

这个对应关系最明确：

```text
Claude autocompact
≈ Codex auto/manual context compaction
```

Codex 当前有两条 compact 路径。

### 本地/inline LLM 摘要

Codex 会向模型发送 summarization prompt，取得最后一条 assistant 摘要，然后构建新的 replacement history。

新的历史包含：

```text
一部分最近用户消息
+ compaction summary
+ 必要的当前初始上下文
```

本地 compact 实现为最近用户消息设置了约 20,000 token 的保留预算；它倒序选择最近用户消息，超出预算时截断最后一条，再把 summary 放在历史末尾。最后通过 `replace_compacted_history()` 替换活动上下文。([GitHub](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/compact.rs))

### `/responses/compact` 远程压缩

支持该能力的 provider 可以调用 Responses compact endpoint，服务端返回一份新的 canonical compacted window。Codex 会安装其 `replacement_history`，过滤可能过期或重复的 developer/context 条目，再重新注入当前会话的权威上下文。([GitHub](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/compact_remote.rs))

OpenAI 官方要求：`/responses/compact` 的返回值应作为下一次请求的完整新上下文使用，不要自行拆解或进一步裁剪，因为它可能不仅包含 compaction item，还包含必须保留的历史条目。([OpenAI开发者](https://developers.openai.com/api/docs/guides/compaction))

Codex 的 compact 同样支持：

```text
手动 /compact
自动 compact
turn 开始前 compact
工具循环中的 mid-turn compact
```

而且源码会记录 `replacement_history`，并警告长 thread 多次 compact 后准确性可能下降。([GitHub](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/compact.rs))

---

# 六、Claude 与 Codex 的对应关系

```text
Claude microcompact
    ↓ 最接近
Codex tool-output truncation
但 Codex 通常在结果首次入库时处理，不是等它变旧
```

```text
Claude context collapse
    ↓ 没有严格客户端等价物
Codex Responses server-side context management 最接近
但结果是 opaque compaction item，不是多个可见 span summary
```

```text
Claude autocompact
    ↓ 基本直接对应
Codex local summarization / remote /responses/compact
两者都会生成 replacement history
```

最简洁的总图：

```text
Claude Code
────────────────────────────────────────
tool result      → microcompact
局部消息 spans   → context collapse
整个 active ctx  → autocompact


Codex
────────────────────────────────────────
tool result      → 入 history 时 truncation
局部消息 spans   → 无明确同构客户端机制
整个 active ctx  → local/remote compact
服务端长推理     → context_management compaction
```

真正的设计差别是：

> Claude Code 正在尝试建立“工具结果清理 → 局部区间折叠 → 全局摘要”的三级回收体系；Codex 当前公开实现更像“工具输出入库时截断 + 必要时整体 replacement-history compaction”，再由 Responses API 的服务端 compaction 补充长运行过程中的自动回收。

---

# you asked

message time: 2026-07-11 20:24:11

还有就是这两个项目的缓存机制是怎么样的，根据项目的代码内容给我展开讲讲吧

---

# chatgpt response

我会把“缓存”分成四层讲：模型前缀缓存、请求续接缓存、本地会话/索引缓存、以及 compact 对缓存的影响，然后分别对照 Claude Code 与 Codex 源码。

先给结论：

> **Claude Code 的缓存策略偏“显式控制”：客户端决定哪些 system/message/tool 前缀要打 `cache_control`、缓存多久，以及何时编辑缓存。**  
> **Codex 的缓存策略偏“自动匹配 + 会话路由”：服务端自动识别重复前缀，客户端用稳定的 `prompt_cache_key` 提高命中率；同一用户 turn 内还能用 `previous_response_id` 续接。**

两者都不把一个可操作的“KV Cache 对象”交给 CLI。对客户端公开的契约叫 **prompt cache / response continuation**；底层可以理解为复用模型 prefill/KV 计算，但实际存储、分片和淘汰是服务端实现细节。

另外，Claude Code 部分基于你给出的 `Rito-w/ClaudeCode` 仓库。它是公开还原/转存的源码快照，不是 Anthropic 官方源码仓库，因此内部 feature flag 和实验能力可能不适用于所有发行版本。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/utils/api.ts))

# 一、先把“缓存”分成四种

这两个项目里，至少有四类东西经常都被叫作缓存：

```text
1. Prompt/KV prefix cache
   重复前缀不重新做完整 prefill

2. Response continuation state
   用 previous_response_id 接着上次 response

3. Transport cache
   复用 WebSocket/TLS 连接和 sticky routing

4. Local state/cache
   内存 history、JSONL、SQLite、memoize
```

其中只有第 1 类最接近你说的 LLM KV cache。

第 2 类不是简单的 KV 前缀命中，而是“服务端知道上一份 response 的状态”；第 3 类只减少连接建立成本；第 4 类是本地持久化和查询优化，对模型计算缓存没有直接作用。

---

# 二、Claude Code 的缓存机制

## 1. 基础结构：显式缓存断点

Anthropic 的缓存逻辑按下面的逻辑顺序构造：

```text
tools
  ↓
system
  ↓
messages
```

`cache_control` 所在位置表示：从最前面开始，到这个 block 为止，形成一个可复用前缀。下一次请求若前缀相同，就可以命中；前缀不同，则从不同点开始重新计算。Anthropic 默认缓存 TTL 为 5 分钟，也支持 1 小时 TTL。([Claude Platform Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching?utm_source=chatgpt.com))

可以抽象为：

```text
Request 1

[Tools T]
[System S]
[M0 CLAUDE.md]
[U1]
[A1] ← cache_control
```

下一次：

```text
Request 2

[Tools T]             ┐
[System S]            │
[M0 CLAUDE.md]        ├─ 完全相同，可 cache read
[U1]                  │
[A1]                  ┘
[U2]
[A2] ← 新 cache_control
```

客户端仍然发送完整逻辑上下文，但服务端不需要重新计算旧前缀。

---

## 2. System prompt 被刻意切成缓存层

Claude Code 的 `splitSysPromptPrefix()` 并不是把整个 system prompt 同等缓存，而是把它按稳定性拆开。

源码定义了三种路径：

```text
A. Global-cache 模式

attribution header       不缓存
Claude Code identity     不缓存
静态 system 内容         global scope 缓存
动态 system 内容         不缓存
```

```text
B. 有 MCP 等情况，跳过 global cache

attribution header       不缓存
Claude Code identity     org scope
其他 system 内容         org scope
```

```text
C. 默认/第三方 provider

attribution header       不缓存
Claude Code identity     org scope
其他 system 内容         org scope
```

核心就是用 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 把静态 system 前缀和会话动态尾部分开。静态部分可以跨更多请求复用；cwd、环境、会话状态等容易变化的内容不污染前面的稳定缓存。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/utils/api.ts))

最终 `buildSystemPromptBlocks()` 把这些内部块转换成：

```ts
{
  type: "text",
  text: block.text,
  cache_control: {
    type: "ephemeral",
    scope: block.cacheScope,
    ttl: "1h" // 满足条件时
  }
}
```

只有 `cacheScope !== null` 的块才真正挂上 `cache_control`。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/api/claude.ts))

---

## 3. 为什么 TTL 和 feature flag 需要“锁定”

Claude Code 的 `getCacheControl()` 可以返回：

```ts
{
  type: "ephemeral",
  ttl: "1h",
  scope: "global"
}
```

但是否使用 1 小时 TTL，并不是每轮随意重新判断。源码会把用户 eligibility 和 allowlist **锁存在 session state 中**，避免一次会话里突然从 5 分钟切成 1 小时，或者反过来。

原因很直接：

```text
旧请求：
cache_control = { type: ephemeral }

新请求：
cache_control = { type: ephemeral, ttl: 1h }
```

即使文本完全一样，缓存配置本身不同，也可能成为不同缓存键。源码注释直接说，这种 mid-session TTL flip 会打坏约数万 token 的服务端前缀缓存。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/api/claude.ts))

相同思想也出现在 beta headers 上：一些动态 beta 一旦在会话中启用，就保持 sticky-on，避免中途开关造成服务端缓存键变化。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/api/claude.ts))

---

## 4. Message cache：每个请求只放一个主要断点

Claude Code 的 `addCacheBreakpoints()` 有一条非常明确的注释：

```text
Exactly one message-level cache_control marker per request.
```

正常请求通常把 marker 放到最后一条消息；某些 fire-and-forget fork 请求会移到倒数第二条，因为倒数第二条是它和主会话共享的最后前缀位置，避免 fork 单独把自己的尾巴写入缓存。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/api/claude.ts))

这意味着多轮时，marker 大致不断向后移动：

```text
请求 1：
M0 U1 A1*

请求 2：
M0 U1 A1 U2 A2*

请求 3：
M0 U1 A1 U2 A2 U3 A3*
```

`*` 表示最新缓存断点。

旧缓存不是被“移动”了，而是新的、更长前缀被写入缓存；旧前缀可能仍在 TTL 内，供分叉、重试或旧状态请求使用。

---

## 5. Tools 是缓存层级里最靠前的一层

因为 Anthropic 的缓存层次是：

```text
tools → system → messages
```

所以工具 schema 非常关键。

例如旧请求：

```text
Tools:
  Read v1
  Bash v1
  Edit v1
```

新请求：

```text
Tools:
  Read v1
  Bash v1
  Edit v1
  mcp__github__get_issue
```

工具列表变了，最前面的 tools 层就不再一致，后面的 system 和 messages 缓存也很难沿用同一完整前缀。

Claude Code 源码甚至在添加 advisor server tool 时，把它放在已有 tool schema 缓存标记之后，注释明确说，这样切换 advisor 时只会扰动较小的尾部，而不是打坏较大的工具前缀。([GitHub](https://raw.githubusercontent.com/Rito-w/ClaudeCode/main/src/services/api/claude.ts))

这也是动态 MCP 工具加载为什么很重要：如果一次性把所有 MCP schema 都装进去，工具定义既大又容易变化；延迟发现、只加载需要的工具，不仅节省 context，也能减少工具前缀频繁变化。

---

## 6. 修改 CLAUDE.md 会怎样

CLAUDE.md 位于 `messages` 区域比较靠前的位置，而不是 system。

旧请求：

```text
Tools T
System S
Messages:
  CLAUDE.md v1
  U1
  A1
```

新请求：

```text
Tools T
System S
Messages:
  CLAUDE.md v2
  U1
  A1
  U2
```

结果通常是：

```text
Tools T       可继续相同
System S      可继续相同
Messages      从 CLAUDE.md 变化处开始失配
```

因此不是“整个服务端缓存全部被清空”，而是**最长可匹配前缀缩短了**。工具和 system 层仍可能命中，但 CLAUDE.md 及其之后的消息需要重新 prefill。

---

## 7. Cached microcompact：直接编辑缓存视图

这是 Claude Code 比一般 agent harness 更特别的一层。

普通 microcompact 若把：

```text
tool_result = "30,000 tokens 日志"
```

改成：

```text
tool_result = "[Old tool result content cleared]"
```

从该位置之后的普通前缀缓存就会失效。

因此源码提供 cached microcompact：

```text
本地 messages：
仍保留完整 tool_result

发给 API：
给旧 tool_result 加 cache_reference
再发送 cache_edits:
  delete(cache_reference)
```

也就是说，它尽量编辑服务端缓存中的有效上下文，而不修改本地 canonical message。源码明确说，这条路径使用 cache editing API 删除工具结果，同时避免使缓存前缀失效。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

这些 cache edits 不能只发一次后忘记。源码会：

```text
consumePendingCacheEdits()
→ 将 edit 插到对应 user message 位置
→ pinCacheEdits()
→ 后续请求继续在原位置重发
```

因为位置和 edit 本身也成为缓存结构的一部分；若下一轮消失了，新的请求结构又会变化。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

对于长时间未交互、缓存大概率已经过期的情况，Claude Code 会走另一条 time-based microcompact：

```text
缓存本来就冷了
→ 下次反正需要重写完整前缀
→ 先直接清理旧 tool results
→ 减少需要重新计算的 token
```

源码会保留最近若干个可清理工具结果，至少保留一个，其余替换为清理占位符。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/compact/microCompact.ts))

---

## 8. Autocompact 对缓存的影响

Autocompact 会把：

```text
U1 A1 Tool1 Result1 U2 A2 Tool2 Result2 ...
```

替换成：

```text
CompactBoundary
Summary
RecentMessages
Attachments
```

这不是旧前缀的继续追加，而是一次历史重写。

因此：

```text
compact 前 cache prefix
≠ compact 后 cache prefix
```

旧消息级缓存基本不能直接继续使用，compact 后的摘要历史会成为新的缓存起点。

Claude Code 的缓存检测器也专门有 `notifyCompaction()`：compact 后把上一轮 cache-read baseline 清空，避免把“compact 导致的正常 cached-token 下降”误报为异常 cache break。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/api/promptCacheBreakDetection.ts))

---

## 9. Claude Code 甚至有 cache-break 诊断器

源码里的 `recordPromptState()` 会记录客户端能观察到的潜在缓存键因素：

```text
system 文本
tool schemas
cache_control scope / TTL
model
fast mode
global cache strategy
beta headers
effort
extra body parameters
```

它分别对 system、tools 和完整 cache-control 配置做 hash；若前后不同，就能解释为什么缓存命中下降。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/api/promptCacheBreakDetection.ts))

响应回来后，它比较本轮和上轮的 cache-read token：

```text
下降超过 5%
且绝对下降超过 2,000 tokens
→ 认为可能发生 cache break
```

但 cached microcompact 的主动删除和 autocompact 会被视为预期下降，不报警。代码还会区分 5 分钟/1 小时 TTL 过期和客户端内容变化。([GitHub](https://github.com/Rito-w/ClaudeCode/blob/main/src/services/api/promptCacheBreakDetection.ts))

这说明 Claude Code 的缓存不是“顺手挂几个字段”，而是有完整的：

```text
构造
→ 稳定化
→ 编辑
→ 监控
→ 异常解释
```

体系。

---

# 三、Codex 的缓存机制

Codex 与 Claude Code 最大的区别是：

> Codex 一般不在每个内容块上显式标 `cache_control`；OpenAI Prompt Caching 自动识别重复前缀。

## 1. 自动 Prompt Cache

OpenAI Prompt Caching 会自动检测请求中的重复前缀。当前官方文档说明，缓存适用于至少 1,024 token 的 prompt，并在 usage 的 `cached_tokens` 中报告缓存读取量；可缓存前缀不仅包括普通文本，还包括消息、图片、工具定义和结构化输出 schema。([OpenAI开发者](https://developers.openai.com/api/docs/guides/prompt-caching?utm_source=chatgpt.com))

Codex 构建请求时仍然是：

```text
instructions
input[]
tools[]
reasoning
text/output schema
...
```

只要这些内容经过服务端内部序列化后拥有相同前缀，就能复用旧计算。

---

## 2. `prompt_cache_key` 默认使用 thread ID

Codex 源码中：

```rust
fn prompt_cache_key(&self) -> String {
    self.prompt_cache_key_override
        .clone()
        .unwrap_or_else(|| self.state.thread_id.to_string())
}
```

构造每个 Responses 请求时：

```rust
let prompt_cache_key = Some(self.prompt_cache_key());
```

也就是说，同一个 Codex thread 默认持续使用相同的 cache key。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

但这个 key 不是：

```text
“请给我取回 ID=abc 的完整 KV cache”
```

更接近：

```text
“这些请求属于同一个稳定缓存桶，请尽量路由到拥有相关前缀缓存的服务节点”
```

OpenAI 的缓存仍然要求实际 prompt 前缀匹配；`prompt_cache_key` 会与前缀信息一起帮助路由和提高命中率，但不会让两份不同的 tools/instructions/input 被当作相同内容。([OpenAI开发者](https://developers.openai.com/api/docs/guides/prompt-caching?utm_source=chatgpt.com))

---

## 3. 跨用户 turn：完整逻辑历史 + 相同 cache key

假设：

```text
Turn 1:
instructions = I
tools = T
input = [U1, A1]

Turn 2:
instructions = I
tools = T
input = [U1, A1, U2]
```

Codex 在逻辑上重新构造完整 active history，但因为：

```text
I 一样
T 一样
[U1, A1] 是相同前缀
prompt_cache_key 仍是 thread_id
```

服务端可以把旧 prefix 计入 `cached_tokens`，只处理新的 `U2` 以及之后的内容。

因此：

```text
“客户端发送完整 input”
≠
“服务端每次重新算全部 input”
```

---

## 4. 同一用户 turn 内：还有 `previous_response_id`

Codex 比 Claude Code 多一层明显的续接机制。

每次用户提交任务后，Codex 会创建一个 turn-scoped `ModelClientSession`。源码注释说明，这个 session 会保存：

```text
最后一份完整请求
最近 response ID
WebSocket connection
x-codex-turn-state sticky-routing token
```

后续工具循环只有在当前请求是上一请求的增量扩展时，才会发送增量 payload。一个新的用户 turn 必须建立新的 `ModelClientSession`，因为 `x-codex-turn-state` 不能跨 turn 使用。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

例如同一个用户任务中：

```text
Sampling 1:
input = [U1]

Model:
FunctionCall(shell)

Tool result:
FunctionCallOutput(...)
```

下一次可以是：

```text
previous_response_id = resp_1
input = [
  FunctionCallOutput(...)
]
```

而不是再次上传：

```text
[U1, FunctionCall(shell), FunctionCallOutput(...)]
```

Responses WebSocket 官方文档也说明，连接本地会缓存最近 response，以支持低延迟的 `previous_response_id` continuation；若该 response 已不在缓存中，客户端应退回传完整 input。([OpenAI开发者](https://developers.openai.com/api/docs/guides/websocket-mode?utm_source=chatgpt.com))

---

## 5. 什么时候 Codex 不能用增量续接

Codex 不是只检查 input 是否追加，还要求其余重要请求属性完全相同。

源码的 `responses_request_properties_match()` 会比较：

```text
model
instructions
tools
tool_choice
parallel_tool_calls
reasoning
store
stream
include
service_tier
prompt_cache_key
text/output configuration
```

只要其中一个变化，就不能简单地认为“当前请求只是上次 input 的新增后缀”。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

例如：

```text
Sampling 1 tools:
[shell, apply_patch]

Sampling 2 tools:
[shell, apply_patch, mcp__github__get_issue]
```

这时：

```text
previous_tools != current_tools
```

Codex 会放弃该增量复用路径，重新发送完整请求或建立新的 response 链。

---

## 6. WebSocket 连接复用不是 Prompt Cache

Codex 的 `ModelClientState` 还保存：

```rust
cached_websocket_session: StdMutex<WebsocketSession>
```

新 turn 创建 session 时可以取出已有 WebSocket connection，减少重新握手和建连的延迟。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

但要区分：

```text
复用 WebSocket
= 少一次连接建立

复用 previous_response_id
= 复用服务端 response state

命中 prompt cache
= 少做重复 prompt prefill/KV 计算
```

三者可以同时发生，也可以分别失效。

例如 WebSocket 连接仍然活着，但 tools 改了：

```text
连接可继续使用
previous_response_id 增量路径不能使用
新完整请求仍可能部分命中 prompt cache
```

---

## 7. Codex 的 compact 对缓存影响

Codex 调用 `/responses/compact` 时，会把当前：

```text
model
instructions
input
tools
reasoning
prompt_cache_key
```

提交给 compact endpoint，得到一组新的 `ResponseItem`，作为 compact 后的 replacement history。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/core/src/client.rs))

压缩前：

```text
I + T + [U1 A1 Call1 Output1 U2 A2 ...]
```

压缩后：

```text
I + T + [CompactionItem / Summary / RecentItems]
```

旧 conversation input 前缀已经变了，因此旧的长消息前缀缓存不能直接作为新 history 的完整 prefix 使用。之后会以 compacted history 建立新的缓存基础。

如果 Codex 正在使用 `previous_response_id` 链，独立 compact 通常也意味着需要切换到新的有效上下文链，而不是继续假设旧 response state 与新 replacement history 相同。

---

## 8. Codex 本地 SQLite/JSONL 不是 KV Cache

Codex 的 rollout JSONL 用来保存可恢复、可检查的会话事件；SQLite 主要用于线程元数据、索引和快速列表查询。它们可以帮助：

```text
恢复历史
查找 thread
构建 active input
分页和展示
```

但不会让 GPU 直接复用模型 prefill。Rollout recorder 的源码注释明确把 JSONL 定义为用于重放和检查 session 的持久记录。([GitHub](https://github.com/openai/codex/blob/main/codex-rs/rollout/src/recorder.rs?utm_source=chatgpt.com))

因此不要把：

```text
SQLite 查到旧 message
```

理解成：

```text
模型 KV cache 仍在
```

本地历史可以保存几个月，而服务端 prompt cache 可能早已淘汰。

---

# 四、两者的核心差异

| 维度 | Claude Code | Codex |
|---|---|---|
| Prompt 缓存启用方式 | 显式 `cache_control` | 服务端自动 prefix caching |
| 缓存定位 | block 级断点 | 自动重复前缀识别 |
| 稳定路由 key | 主要靠断点、scope、TTL | `prompt_cache_key = thread_id` |
| system 分层 | 静态/动态分块，可设不同 scope | 主要依赖稳定 `instructions` |
| message 策略 | 每请求一个主要 message marker | 自动匹配 `input[]` 前缀 |
| 同 turn 增量续接 | 常规 Messages 调用以完整 active messages 为主 | WebSocket 可用 `previous_response_id + delta` |
| 工具变化影响 | tools 位于缓存层级最前，影响很大 | tools 不同会破坏前缀并禁止 WS 增量复用 |
| 清旧 tool result | cache edits / time-based microcompact | 更多依赖入库截断与整体 compact |
| compact 后 | 新摘要成为新的缓存前缀 | replacement history 成为新的缓存前缀 |
| 缓存诊断 | 有专门 cache-break detector | 主要通过 `cached_tokens` 和 telemetry 观察 |

---

# 五、用一个完整例子对比

## Claude Code

```text
Request 1

Tools T
System S_static [cached]
System S_dynamic
Messages:
  CLAUDE.md
  U1
  A1 [cache marker]
```

```text
Request 2

Tools T                        cache hit
System S_static                cache hit
System S_dynamic               若相同则继续命中
CLAUDE.md U1 A1                cache hit
U2 ToolCall ToolResult         新计算
A2 [new cache marker]          写入更长缓存
```

如果修改工具 schema：

```text
T → T2
```

则从最前面的 tools 层开始变化。

如果只修改 CLAUDE.md：

```text
Tools/System 仍可复用
messages 从 CLAUDE.md 开始重建
```

如果 cached microcompact 删除旧 tool result：

```text
本地历史不动
服务端 cache view 做 delete edit
尽量保留其余前缀
```

如果 autocompact：

```text
旧 messages 被 Summary 取代
创建新的缓存前缀
```

---

## Codex

```text
User Turn 1 / Sampling 1

prompt_cache_key = thread-123

instructions = I
tools = T
input = [U1]
```

模型调用工具后，同一个 turn：

```text
Sampling 2

previous_response_id = resp-1
input = [FunctionCallOutput]
```

这里主要复用 response continuation state，不需要再次上传完整逻辑 input。

用户后来提交 U2：

```text
User Turn 2

新 ModelClientSession
prompt_cache_key 仍是 thread-123

instructions = I
tools = T
input = [U1, Call, Output, A1, U2]
```

虽然新 turn 逻辑上重建完整 input，但旧前缀可通过 prompt caching 命中。

如果工具列表、instructions 或 reasoning 设置改变：

```text
WebSocket delta reuse 条件失败
完整请求重发
prompt cache 只匹配到仍然相同的最长前缀
```

---

# 最准确的一句话

```text
Claude Code：
客户端精确设计“哪里是缓存边界”，
并主动维护、编辑和诊断这些缓存边界。

Codex：
客户端保持 thread key 和请求前缀稳定，
让服务端自动做 prompt caching；
同一用户 turn 内再叠加 previous_response_id 增量续接。
```

两者最终遵守的是同一个基本原则：

> **把最稳定、最昂贵的内容放在逻辑前缀；把经常变化的 user prompt、tool result 和动态状态尽量放在后缀。只要前缀不变，就复用；一旦中间位置变化，只能复用变化点以前的最长相同前缀。**