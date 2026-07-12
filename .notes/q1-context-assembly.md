# Q1：上下文是怎么塞进 LLM 的？——ClaudeCode vs Codex 请求体组装全还原

> 目标：还原"一次真实请求"的完整结构——system prompt 在哪、项目指令（CLAUDE.md / AGENTS.md）在哪、历史消息如何排列、工具结果以什么 role 回填、图片/文件如何编码。
> 结论均指到 `文件:行号`，常量给确切值。两个项目分别用**不同的模型 API 协议**：ClaudeCode → Anthropic Messages API（`system` + `messages[]` + `tools[]`）；Codex → OpenAI Responses API（`instructions` + `input[]` + `tools[]`）。这是所有差异的根源。

---

## 一、ClaudeCode（Anthropic Messages API）

### 1.1 最终请求体长什么样

请求体在 `src/services/api/claude.ts` 的 `queryModel` 内部函数 `paramsFromContext` 里拼出，返回对象在 **claude.ts:1699-1728**：

```js
return {
  model: normalizeModelStringForAPI(options.model),
  messages: addCacheBreakpoints(          // ← 历史消息（含工具结果、图片）
    messagesForAPI, enablePromptCaching, options.querySource,
    useCachedMC, consumedCacheEdits, consumedPinnedEdits, options.skipCacheWrite,
  ),
  system,                                 // ← system prompt（TextBlockParam[]）
  tools: allTools,                        // ← toolSchemas + extraToolSchemas
  tool_choice: options.toolChoice,
  ...(useBetas && { betas: betasParams }),
  metadata: getAPIMetadata(),
  max_tokens: maxOutputTokens,
  thinking,
  ...(temperature !== undefined && { temperature }),
  ...(contextManagement && ... && { context_management: contextManagement }),
  ...extraBodyParams,
  ...(Object.keys(outputConfig).length > 0 && { output_config: outputConfig }),
  ...(speed !== undefined && { speed }),
}
```

三块核心：`system`（数组化的系统提示，每块可带 cache_control）、`messages`（会话历史）、`tools`。注意 **`system` 是一个 `TextBlockParam[]` 数组，不是一整个字符串**——这是为了 prompt cache 分块。

### 1.2 System Prompt：分段数组 + 缓存边界

`getSystemPrompt()` 在 **prompts.ts:444** 返回 `Promise<string[]>`（一个字符串数组，每个元素是一"段"）。段的顺序在 **prompts.ts:560-576**：

```js
return [
  // --- 静态内容（可跨 org 缓存）---
  getSimpleIntroSection(outputStyleConfig),   // "You are an interactive agent..."
  getSimpleSystemSection(),                    // # System
  ...getSimpleDoingTasksSection() ...,         // # Doing tasks
  getActionsSection(),                         // # Executing actions with care
  getUsingYourToolsSection(enabledTools),      // # Using your tools
  getSimpleToneAndStyleSection(),              // # Tone and style
  getOutputEfficiencySection(),                // # Output efficiency / # Communicating with the user
  // === 缓存边界标记 ===
  ...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
  // --- 动态内容（registry 管理，每会话/每轮可变）---
  ...resolvedDynamicSections,   // session_guidance / memory / env_info_simple(# Environment) /
                                // language / output_style / mcp_instructions / scratchpad /
                                // frc / summarize_tool_results / [numeric_length_anchors] /
                                // [token_budget] / [brief]
].filter(s => s !== null)
```

`SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'`（**prompts.ts:114**）是关键：它把"跨用户可缓存的静态前缀"和"会话相关的动态内容"切开。注释（prompts.ts:105-113）明确警告：改动这个 marker 必须同步改 `utils/api.ts` 的 `splitSysPromptPrefix` 和 `claude.ts` 的 `buildSystemPromptBlocks`。

**intro 原文**（prompts.ts:179-183）：

```
You are an interactive agent that helps users with software engineering tasks. Use the instructions below and the tools available to you to assist the user.

<CYBER_RISK_INSTRUCTION>
IMPORTANT: You must NEVER generate or guess URLs for the user unless you are confident that the URLs are for helping the user with programming. You may use URLs provided by the user in their messages or local files.
```

在数组交给 API 前，`queryModel` 在 **claude.ts:1358-1369** 还会在**最前面**塞两块：

```js
systemPrompt = asSystemPrompt([
  getAttributionHeader(fingerprint),   // "x-anthropic-billing-header: cc_version=...; cc_entrypoint=..."
  getCLISyspromptPrefix({ isNonInteractive, hasAppendSystemPrompt }),  // "You are Claude Code, ..."
  ...systemPrompt,
  ...(advisorModel ? [ADVISOR_TOOL_INSTRUCTIONS] : []),
  ...(injectChromeHere ? [CHROME_TOOL_SEARCH_INSTRUCTIONS] : []),
].filter(Boolean))
```

- `getCLISyspromptPrefix()`（**system.ts:30-46**）返回身份前缀，值有三种：
  - `DEFAULT_PREFIX = "You are Claude Code, Anthropic's official CLI for Claude."`（system.ts:10）
  - `AGENT_SDK_CLAUDE_CODE_PRESET_PREFIX`（system.ts:11，非交互 + append prompt）
  - `AGENT_SDK_PREFIX = "You are a Claude agent, built on Anthropic's Claude Agent SDK."`（system.ts:12）
- `getAttributionHeader()`（**system.ts:73-95**）本身是一段 system 文本块 `x-anthropic-billing-header: cc_version=${MACRO.VERSION}.${fingerprint}; cc_entrypoint=...`，含 `cch=00000` 占位符（原生客户端认证用，运行时被 Bun HTTP 栈覆写）。

最后 `buildSystemPromptBlocks()`（**claude.ts:3213-3237**）把 `string[]` 变成 `TextBlockParam[]`：

```js
return splitSysPromptPrefix(systemPrompt, { skipGlobalCacheForSystemPrompt }).map(block => ({
  type: 'text' as const,
  text: block.text,
  ...(enablePromptCaching && block.cacheScope !== null && {
    cache_control: getCacheControl({ scope: block.cacheScope, querySource }),
  }),
}))
```

`splitSysPromptPrefix`（**utils/api.ts** 附近）把 attribution header 单独成块（`cacheScope: null`），CLI 前缀成块（`cacheScope: 'org'`），其余 join 后成块（`cacheScope: 'org'`）——见 utils/api.ts:411-434。

### 1.3 env / git 上下文：拼进 system 尾部

- `computeSimpleEnvInfo()`（**prompts.ts:651-710**）生成 `# Environment` 段，含 `Primary working directory`、`Is a git repository`、`Platform`、`Shell:`、`OS Version`、模型说明 + 知识截止日期。它作为 `env_info_simple` 动态段进入 system 数组。
- **git status** 走另一条路：`getSystemContext()`（**context.ts:116-150**）返回 `{ gitStatus }`，gitStatus 文本在 context.ts:96-103（"This is the git status at the start of the conversation..."，含 branch / main branch / git user / status / recent commits，`git status --short` 截断上限 `MAX_STATUS_CHARS = 2000`，context.ts:20）。这个 systemContext 通过 `appendSystemContext()`（**utils/api.ts:437-447**）**追加到 system prompt 末尾**：

```js
export function appendSystemContext(systemPrompt, context) {
  return [
    ...systemPrompt,
    Object.entries(context).map(([key, value]) => `${key}: ${value}`).join('\n'),
  ].filter(Boolean)
}
```

调用点在 **query.ts:449-451**（`fullSystemPrompt = asSystemPrompt(appendSystemContext(systemPrompt, systemContext))`）。所以 **git 状态在 system 里，不在 user 消息里**。

### 1.4 项目指令 CLAUDE.md：作为"第一条 user 消息"注入

CLAUDE.md 不在 system prompt！它在 `getUserContext()`（**context.ts:155-189**）：

```js
return {
  ...(claudeMd && { claudeMd }),
  currentDate: `Today's date is ${getLocalISODate()}.`,
}
```

`claudeMd` 由 `getClaudeMds(filterInjectedMemoryFiles(await getMemoryFiles()))` 加载（context.ts:170-172）。这个 userContext 通过 `prependUserContext()`（**utils/api.ts:449-474**）**塞成会话的第一条 user 消息**：

```js
return [
  createUserMessage({
    content: `<system-reminder>\nAs you answer the user's questions, you can use the following context:\n${
      Object.entries(context).map(([key, value]) => `# ${key}\n${value}`).join('\n')}

      IMPORTANT: this context may or may not be relevant to your tasks. You should not respond to this context unless it is highly relevant to your task.\n</system-reminder>\n`,
    isMeta: true,
  }),
  ...messages,
]
```

调用点在 **query.ts:660**：`messages: prependUserContext(messagesForQuery, userContext)`。
（实证：本 agent 自己收到的上下文就是这个格式——`<system-reminder>\nAs you answer the user's questions, you can use the following context:\n# userEmail ... # currentDate ...`。CLAUDE.md 内容会以 `# claudeMd` 段出现。）

**要点**：CLAUDE.md 用 `<system-reminder>` 包裹、`isMeta:true`、放在**第一条 user 消息**，而不是 system——这样它不污染可跨用户缓存的 system 前缀。

### 1.5 历史消息排列 + 缓存断点

- `messagesForAPI = normalizeMessagesForAPI(messages, filteredTools)`（**claude.ts:1266**），随后 `ensureToolResultPairing`（1301，保证每个 tool_use 都有配对 tool_result）、`stripAdvisorBlocks`（1305）、`stripExcessMediaItems`（1312，限制图片数量）。
- `addCacheBreakpoints()`（**claude.ts:3063-3211**）把内部 `UserMessage | AssistantMessage` 转成 `MessageParam[]`，并插入**恰好一个** message 级 cache_control marker：

```js
// 注释 3078-3088：Exactly one message-level cache_control marker per request.
const markerIndex = skipCacheWrite ? messages.length - 2 : messages.length - 1
```

普通请求 marker 打在**最后一条消息**；fire-and-forget fork（skipCacheWrite）打在倒数第二条。转换器 `userMessageToMessageParam`（**claude.ts:588-631**）和 `assistantMessageToMessageParam`（**claude.ts:633-674**）负责把 cache_control 挂到对应块的最后一个 content block 上（assistant 消息会跳过 thinking / redacted_thinking 块）。

### 1.6 工具结果：以 role='user' 回填

工具执行完，结果**作为一条 role:'user' 消息**返回，里面是 `type:'tool_result'` 的 content block。见 `toolExecution.ts:397-408`（无此工具的错误）、`toolExecution.ts:479-484`（调用异常），以及 `utils/messages.ts:626-629`（正常结果构造）：

```js
message: createUserMessage({
  content: [{
    type: 'tool_result',
    content: `<tool_use_error>...</tool_use_error>`,   // 或正常结果
    is_error: true,                                    // 出错时
    tool_use_id: toolUse.id,                            // 配对 assistant 的 tool_use
  }],
  toolUseResult: ...,
  sourceToolAssistantUUID: assistantMessage.uuid,
})
```

即：assistant 发 `tool_use` → 系统用一条 **user 消息**（内含 `tool_result` block）回填。这是 Anthropic Messages API 的标准形态。`addCacheBreakpoints` 里还会给"缓存前缀内"的 tool_result 加 `cache_reference`（claude.ts:3164-3208）。

### 1.7 图片 / 文件编码：base64 source block

`FileReadTool.ts` 读图片返回 Anthropic 标准图片块（**FileReadTool.ts:660-664 / 928-933**）：

```js
{
  type: 'image',
  source: {
    type: 'base64',
    media_type: `image/${mediaType}`,   // e.g. image/png
    data: buffer.toString('base64'),
  },
}
```

PDF 走 document 块（**FileReadTool.ts:1006-1008**）：`{ type:'document', source:{ type:'base64', media_type:'application/pdf', data } }`。这些块可以内嵌在 tool_result（user 消息）里，也可以直接进 user 消息。

---

## 二、Codex（OpenAI Responses API）

### 2.1 最终请求体：`ResponsesApiRequest`

组装在 `codex-rs/core/src/client.rs`（`build_responses_request`，**client.rs:826-908**）：

```rust
let request = ResponsesApiRequest {
    model: model_info.slug.clone(),
    instructions,                    // ← system prompt（一整个 String！）
    input,                           // ← Vec<ResponseItem>（会话历史 + 上下文注入）
    tools,
    tool_choice: "auto".to_string(),
    parallel_tool_calls: prompt.parallel_tool_calls && !model_info.use_responses_lite,
    reasoning: Some(reasoning),
    store: provider.is_azure_responses_endpoint(),
    stream: true,
    stream_options,
    include: vec!["reasoning.encrypted_content".to_string()],
    service_tier,
    prompt_cache_key: Some(self.prompt_cache_key()),
    text,
    client_metadata: Some(responses_metadata.client_metadata()),
};
```

**核心区别**：system prompt 是一个**顶层 `instructions: String` 字段**，不在 `input` 数组里；`input` 是 `Vec<ResponseItem>`——会话历史 + 所有注入的上下文块都在这里，按顺序排列。

`instructions` / `tools` 的赋值逻辑（**client.rs:842-863**）对新模型有分支：

```rust
let (instructions, tools) = if model_info.use_responses_lite {
    // responses-lite：instructions 不作为顶层字段，而是塞成 developer 角色的 Message 放 input 最前
    let mut prefix = vec![ResponseItem::AdditionalTools { id: None, role: "developer".into(), tools }];
    if !prompt.base_instructions.text.is_empty() {
        prefix.push(ResponseItem::Message {
            id: None, role: "developer".to_string(),
            content: vec![ContentItem::InputText { text: prompt.base_instructions.text.clone() }],
            phase: None, internal_chat_message_metadata_passthrough: None,
        });
    }
    input.splice(0..0, prefix);
    (String::new(), None)
} else {
    (prompt.base_instructions.text.clone(), Some(tools))   // 常规路径：顶层 instructions 字符串
};
```

### 2.2 Prompt 结构 + 一次 turn 的组装

`Prompt`（**client_common.rs:18-36**）是发往模型的 payload 抽象：

```rust
pub struct Prompt {
    pub input: Vec<ResponseItem>,      // 会话上下文
    pub(crate) tools: Vec<ToolSpec>,
    pub(crate) parallel_tool_calls: bool,
    pub base_instructions: BaseInstructions,   // system prompt
    pub output_schema: Option<Value>,
    pub output_schema_strict: bool,
}
```

`build_prompt()`（**turn.rs:1085-1101**）在每个 turn 组一次：

```rust
Prompt {
    input,                                          // = context_manager.for_prompt(...)
    tools: router.model_visible_specs(),            // 每 turn 重算可见工具
    parallel_tool_calls: turn_context.model_info.supports_parallel_tool_calls,
    base_instructions,                              // = sess.get_base_instructions()
    output_schema: turn_context.final_output_json_schema.clone(),
    output_schema_strict: !is_guardian_reviewer_source(...),
}
```

`input` 来自 `ContextManager::for_prompt()`（**context_manager/history.rs:141-144**）——它做一次 normalize，并在模型不支持图片时剥掉图片：

```rust
pub(crate) fn for_prompt(mut self, input_modalities: &[InputModality]) -> Vec<ResponseItem> {
    self.normalize_history(input_modalities);
    self.items
}
```

调用点 **turn.rs:1145-1157**：`prompt_input` 优先用本 turn 新输入，否则 `sess.clone_history().for_prompt(...)`。

### 2.3 System Prompt：`prompt.md` 一整块

- `BASE_INSTRUCTIONS = include_str!("../prompt.md")`（**models-manager/src/model_info.rs:17**），即 `codex-rs/models-manager/prompt.md`（277 行）。开头原文：

```
You are a coding agent running in the Codex CLI, a terminal-based coding assistant. Codex CLI is an open source project led by OpenAI. You are expected to be precise, safe, and helpful.
```

- 里面包含大段固定内容：`# How you work`（Personality / Responsiveness / Planning / Task execution / Ambition vs. precision / Presenting your work）、`# Tool Guidelines`。**注意 prompt.md:17-27 有专门的 "# AGENTS.md spec" 段**，告诉模型如何处理 AGENTS.md（作用域、优先级、"CWD 到根的 AGENTS.md 已随 developer message 提供、无需重读"）。
- `get_model_instructions(personality)`（**model_info.rs:171**）在有 personality 时包装成 `{DEFAULT_PERSONALITY_HEADER}\n\n{PERSONALITY_PLACEHOLDER}\n\n{BASE_INSTRUCTIONS}`。`models.json` 可按模型覆盖 `base_instructions`，服务端也可下发覆盖（recon-cx §6）。
- （坑）`codex-rs/core/*.md` 里那几个 `*_prompt.md` 是**死文件**，全仓无 Rust `include_str!` 引用（recon-cx §6 已标注）。

### 2.4 项目指令 AGENTS.md + 环境上下文：注入 `input` 前部的 developer/user 消息

关键函数 `build_initial_context_with_world_state_and_mcp()`（**session/mod.rs:3187-3490**）。它维护三个桶：

```rust
let mut developer_sections = Vec::<String>::with_capacity(8);      // → 一条 developer 消息
let mut contextual_user_sections = Vec::<String>::with_capacity(2);// → 一条 user 消息
let mut separate_developer_sections = Vec::<String>::new();        // → 各自独立 developer 消息
```

往 `developer_sections` 里塞的（session/mod.rs:3214-3430）：模型切换提示、`PermissionsInstructions`（沙箱/审批策略）、`developer_instructions`、`CollaborationModeInstructions`、`PersonalitySpecInstructions`、`AvailableSkillsInstructions`、`TokenBudgetContext` 等。

**AGENTS.md 和环境上下文都走 `world_state.render_full()`**（**session/mod.rs:3431-3437**），按 fragment 的 `role()` 分流：

```rust
for fragment in world_state.render_full() {
    match fragment.role() {
        "developer" => developer_sections.push(fragment.render()),
        "user"      => contextual_user_sections.push(fragment.render()),
        _ => {}
    }
}
```

- **AGENTS.md = `UserInstructions` fragment**（**context/user_instructions.rs**）：`role()` 返回 `"user"`（user_instructions.rs:10），渲染标记 `("# AGENTS.md instructions", "</INSTRUCTIONS>")`（user_instructions.rs:19），body 形如 `{directory}\n\n<INSTRUCTIONS>\n{text}\n`（user_instructions.rs:28）。它由 `world_state/agents_md.rs:67` 构造。→ 进 **contextual_user（role:"user"）消息**。
- **环境上下文 = `EnvironmentsState`**（**context/world_state/environment.rs:16**）：`role()` 也返回 `"user"`（environment.rs:149-151）。它渲染成 XML 块（open/close = `ENVIRONMENT_CONTEXT_OPEN_TAG`/`CLOSE_TAG`，environment.rs:356-360），内含 `<cwd>`、`<shell>`（environment.rs:248/257）、`current_date`、`timezone`、`<network>`、`<filesystem>`、subagents。→ 也进 **contextual_user（role:"user"）消息**。
  - `<filesystem>` 由 `FileSystemContext::render()`（**environment_context.rs:60-72**）产出，形如 `<filesystem><workspace_roots><root>...</root></workspace_roots><permission_profile type="managed"><file_system type="restricted">...</file_system></permission_profile></filesystem>`。
  - `<network>` 由 `NetworkContext::render()`（environment_context.rs:227-233）产出。

最后打包成 `ResponseItem`（**session/mod.rs:3442-3489**）：

```rust
let mut items = Vec::with_capacity(4);
if let Some(dev_msg) = build_developer_update_item(developer_sections) { items.push(dev_msg); }
for section in separate_developer_sections { ... items.push(build_developer_update_item(vec![section])); }
// multi-agent usage hint / mode ...
if let Some(user_msg) = build_contextual_user_message(contextual_user_sections) { items.push(user_msg); }
// guardian policy 单独 developer 消息 ...
```

`build_developer_update_item` / `build_contextual_user_message`（**context_manager/updates.rs:193-238**）落到同一个 `build_text_message`：

```rust
fn build_text_message(role: &str, text_sections: Vec<String>) -> Option<ResponseItem> {
    if text_sections.is_empty() { return None; }
    let content = text_sections.into_iter().map(|text| ContentItem::InputText { text }).collect();
    Some(ResponseItem::Message { id: None, role: role.to_string(), content, phase: None,
        internal_chat_message_metadata_passthrough: None })
}
```

即：**AGENTS.md + 环境上下文合并进一条 `role:"user"` 的 Message；权限/技能/协作等指令合并进一条 `role:"developer"` 的 Message**，都排在 `input` 靠前的位置（作为 initial context）。

### 2.5 历史消息与角色：ResponseItem 枚举

`ResponseItem`（**protocol/src/models.rs:935**）是 `input` 的元素类型，`#[serde(tag = "type", rename_all = "snake_case")]`。主要变体：

```rust
pub enum ResponseItem {
    AdditionalTools { id, role: String, tools: Vec<Value> },
    Message { id, role: String, content: Vec<ContentItem>, phase: Option<MessagePhase>, ... },  // 944
    AgentMessage { id, author, recipient, content: Vec<AgentMessageInputContent>, ... },        // 960
    Reasoning { ... },                                                                          // 971
    FunctionCall { ... },                                                                       // 997  模型发起的工具调用
    FunctionCallOutput { call_id, output: FunctionCallOutputPayload, ... },                     // 1034 工具结果
    CustomToolCall / CustomToolCallOutput / LocalShellCall / WebSearchCall /
    ToolSearchCall / ImageGenerationCall / Compaction / ... / Other
}
```

`role` 是**自由字符串**——`"user"` / `"assistant"` / `"developer"` / `"system"` 都能出现在 `Message.role` 上（Anthropic 只有 user/assistant + 独立 system 字段，这是一大结构差异）。

`ContentItem`（**models.rs:845-858**）：

```rust
pub enum ContentItem {
    InputText { text: String },
    InputImage { image_url: String, detail: Option<ImageDetail> },
    OutputText { text: String },
}
```

### 2.6 工具结果：独立的 `function_call_output` item（不是 user 消息）

Codex 里工具结果**不是**一条 user 消息，而是一个专门的 item 类型 `ResponseItem::FunctionCallOutput`（**models.rs:1034**），与模型发出的 `FunctionCall`（models.rs:997）按 `call_id` 配对。输出内容是 `FunctionCallOutputPayload`，其 content 用 `FunctionCallOutputContentItem`（**models.rs:1832-1847**）：

```rust
pub enum FunctionCallOutputContentItem {
    InputText { text: String },
    InputImage { image_url: String, detail: Option<ImageDetail> },   // 工具结果可带图
    EncryptedContent { encrypted_content: String },
}
```

这是 Responses API 的原生形态——工具调用/结果是**结构化 item**，而非塞进 user/assistant 的 message content。

### 2.7 图片 / 文件编码：`image_url` 字符串 + detail 级别

Codex 图片是 `image_url: String`（data URI 或 URL）**加一个 detail 级别**，不是 Anthropic 那种 `source:{type:base64,...}` 结构。`ImageDetail`（**models.rs:881-890**）：`Auto / Low / High / Original`，`DEFAULT_IMAGE_DETAIL = ImageDetail::High`（models.rs:890）。

对 responses-lite 或不支持图片的模型有两处降级：

- `strip_image_details()`（**client_common.rs:64-102**）：把所有 `InputImage.detail` 置 `None`（省 token）。入口 `get_formatted_input_for_request`（client_common.rs:52-62）在 `use_responses_lite` 时调用。
- `for_prompt(input_modalities)` 在 `input_modalities` 不含 `Image` 时，`normalize_history` 直接从消息与工具输出里剥掉图片（history.rs:137-144 注释）。另有 `replace_last_turn_images()`（history.rs:208-238）把工具输出里的图片替换成占位文本。

---

## 三、对比：两者的取舍差异

| 维度 | ClaudeCode（Anthropic Messages API） | Codex（OpenAI Responses API） |
|---|---|---|
| **API 协议** | `system[] + messages[] + tools[]` | `instructions(String) + input[] + tools[]` |
| **System prompt 形态** | **分段 `TextBlockParam[]` 数组**，每块可挂 `cache_control`，中间插 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`（prompts.ts:114/560-576） | **单个 `instructions` 字符串**（`prompt.md` 全文，model_info.rs:17）；仅 responses-lite 模型改塞成 input 里的 developer Message（client.rs:842-860） |
| **身份前缀** | 独立 system 块 `"You are Claude Code..."`（system.ts:10-12），可 org 级缓存 | 写死在 `prompt.md` 第一行 |
| **项目指令 CLAUDE.md / AGENTS.md** | CLAUDE.md → `<system-reminder>` 包裹的**第一条 user 消息**（api.ts:449-474，isMeta），`# claudeMd` 段 | AGENTS.md → `UserInstructions` fragment，`role:"user"`（user_instructions.rs:10），`# AGENTS.md instructions / <INSTRUCTIONS>` 标记，合进 input 靠前的 contextual-user 消息（session/mod.rs:3431-3472） |
| **env / cwd / git 上下文** | env 进 system 的 `# Environment` 动态段（prompts.ts:651）；git status **追加到 system 尾部**（appendSystemContext，api.ts:437） | 环境进 `role:"user"` 的 `<environment_context>` XML 块（environment.rs:149/356）；权限/沙箱进 `role:"developer"` 消息（session/mod.rs:3222） |
| **可用 role** | 仅 user / assistant（system 是独立字段） | user / assistant / **developer** / system（`Message.role` 是自由字符串，models.rs:948），外加结构化 item 类型 |
| **工具结果回填** | **user 消息**内的 `type:'tool_result'` block（toolExecution.ts:400，配 tool_use_id） | 独立 item `FunctionCallOutput`（models.rs:1034，配 call_id），非 user 消息 |
| **图片编码** | `{type:'image', source:{type:'base64', media_type, data}}`（FileReadTool.ts:660） | `image_url: String`（data URI）+ `detail: High`（models.rs:849/890） |
| **prompt cache 策略** | 客户端**显式** cache_control 断点：system 分块 + 恰好 1 个 message 级 marker（claude.ts:3089）+ 边界 marker + tool_result 的 cache_reference | 服务端托管：`prompt_cache_key`（client.rs:888）+ `store` 标志，客户端不打断点 |
| **上下文注入时机** | 每次 query 由 `prependUserContext`/`appendSystemContext` 现拼（query.ts:449/660） | 每次 turn 由 `build_initial_context_*` 重建成 ResponseItems 装进 history（turn.rs:1145，history.for_prompt） |

**为什么这样取舍**：

1. **协议决定形态**。Anthropic Messages API 把 system 单列、工具结果必须以 user 角色的 tool_result 回填、图片用 base64 source——ClaudeCode 只能顺着来。OpenAI Responses API 把 instructions 单列为字符串、支持 developer 角色、工具调用/结果是一等 item、图片走 image_url——Codex 顺着来。所以"工具结果的 role""图片编码"差异本质是**两家 API 契约不同**，不是设计偏好。

2. **缓存经济学驱动 ClaudeCode 的复杂度**。ClaudeCode 把 system 切成"静态可跨 org 缓存前缀 + 动态尾部"，并用 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` + 每会话变量后置（prompts.ts:343-351 注释解释：任何会话级 bit 前置都会让 Blake2b 前缀哈希变体翻倍 2^N），再加恰好一个 message 级 cache_control marker。这是因为 Anthropic 缓存要客户端显式打断点。Codex 把缓存丢给服务端（`prompt_cache_key`），客户端零断点逻辑——**更简单，但对缓存命中率的控制更弱**。

3. **项目指令位置的共识**：两者都**不把 CLAUDE.md/AGENTS.md 放进可缓存的 system 前缀**——ClaudeCode 放第一条 user 消息，Codex 放 input 前部的 user 消息——因为项目指令随 cwd/仓库变化，放进 system 会天天击穿缓存。区别只是包装标记（`<system-reminder>` vs `# AGENTS.md instructions/<INSTRUCTIONS>`）。

4. **developer 角色的价值**：Codex 有 developer 角色，可以把"权限/沙箱/技能/协作模式"等**系统级但每 turn 可变**的指令，与"用户级 AGENTS.md/环境"分成两条消息（developer vs user），层次更清晰、也贴合 Responses API 的 system>developer>user 优先级语义（prompt.md:26 明确"Direct system/developer/user instructions take precedence over AGENTS.md"）。ClaudeCode 无 developer 角色，只能靠 `<system-reminder>` 文本约定 + isMeta 标记来区分"系统注入"和"真实用户输入"（prompts.ts:131-133 的 system-reminder 说明）。

---

## 四、关键文件:行号索引

**ClaudeCode**
- 请求体组装：`src/services/api/claude.ts:1699-1728`（`paramsFromContext` 返回）、`:1358-1369`（system 前缀拼接）、`:1266-1319`（messagesForAPI 归一化）
- System prompt：`src/constants/prompts.ts:444`（`getSystemPrompt`）、`:560-576`（段序）、`:114`（边界 marker）、`:651-710`（`computeSimpleEnvInfo`）
- 身份前缀 / attribution：`src/constants/system.ts:10-46`、`:73-95`
- system 分块 / 缓存：`src/services/api/claude.ts:3213-3237`（`buildSystemPromptBlocks`）、`:3063-3211`（`addCacheBreakpoints`）、`src/utils/api.ts:411-434`（`splitSysPromptPrefix`）
- 上下文注入：`src/utils/api.ts:437-447`（`appendSystemContext`）、`:449-474`（`prependUserContext`）；`src/context.ts:96-103/116-150/155-189`（git/system/user context）
- 调用点：`src/query.ts:449-451`（append system）、`:660`（prepend user）
- 消息转换：`src/services/api/claude.ts:588-674`
- 工具结果：`src/services/tools/toolExecution.ts:397-408/479-484`、`src/utils/messages.ts:626-629`
- 图片/PDF：`src/tools/FileReadTool/FileReadTool.ts:660-664/928-933/1006-1008`

**Codex**
- 请求体组装：`codex-rs/core/src/client.rs:826-908`（`build_responses_request`）、`:842-863`（instructions/tools 分支）
- Prompt / build：`codex-rs/core/src/client_common.rs:18-62`、`codex-rs/core/src/session/turn.rs:1085-1101`（`build_prompt`）、`:1145-1157`
- System prompt：`codex-rs/models-manager/prompt.md`（1-277）、`codex-rs/models-manager/src/model_info.rs:17/171`
- 初始上下文：`codex-rs/core/src/session/mod.rs:3187-3490`（`build_initial_context_with_world_state_and_mcp`）、`:3431-3437`（world_state 分流）、`:3442-3489`（打包 items）
- 消息构造：`codex-rs/core/src/context_manager/updates.rs:193-238`（`build_developer_update_item`/`build_contextual_user_message`/`build_text_message`）
- AGENTS.md：`codex-rs/core/src/context/user_instructions.rs:1-30`、`codex-rs/core/src/context/world_state/agents_md.rs:67-72`
- 环境上下文：`codex-rs/core/src/context/world_state/environment.rs:16-164/248-361`、`codex-rs/core/src/context/environment_context.rs:60-72/227-233`
- ResponseItem / ContentItem：`codex-rs/protocol/src/models.rs:845-858`（ContentItem）、`:935-1077`（ResponseItem，Message@944 / FunctionCall@997 / FunctionCallOutput@1034）、`:1832-1847`（FunctionCallOutputContentItem）、`:881-890`（ImageDetail）
- 历史容器：`codex-rs/core/src/context_manager/history.rs:121-144`（record_items/for_prompt）、`:208-238`（replace_last_turn_images）
- 图片剥离：`codex-rs/core/src/client_common.rs:64-102`（`strip_image_details`）
