# Q2：工具注册表以何种形式告诉 LLM？（ClaudeCode vs Codex 对比深挖）

> 问题：工具定义最终以什么形式出现在 API 请求里？JSON Schema？拼进 system prompt 的纯文本？还是走 API 的 `tools` 字段？还原真实 payload 结构，说清楚工具描述写法讲究，以及工具多了后如何控制 token 开销。
>
> 结论先行（一句话）：**两个项目都不把工具塞进 system prompt，而是走各自 API 的独立 `tools` 数组字段，内容是 JSON Schema。** ClaudeCode 走 Anthropic Messages API，schema 由 Zod 自动转 JSON Schema；Codex 走 OpenAI Responses API，schema 由 Rust 结构体手写。两者都用「延迟加载 + 工具搜索（ToolSearch/tool_search）」来压 token。

---

## 一、ClaudeCode（Anthropic Messages API）

### 1.1 走的是 API 的 `tools` 字段，不是 system prompt

最终请求体在 `src/services/api/claude.ts:1697-1720` 组装，`tools` 是一个和 `system`、`messages` 平级的**独立顶层字段**：

```js
// src/services/api/claude.ts:1697
return {
  model: normalizeModelStringForAPI(options.model),
  messages: addCacheBreakpoints(messagesForAPI, ...),
  system,                       // ← system prompt 在这里，工具不在里面
  tools: allTools,              // ← 工具定义走这个独立数组
  tool_choice: options.toolChoice,
  ...(useBetas && { betas: betasParams }),
  metadata: getAPIMetadata(),
  max_tokens: maxOutputTokens,
  thinking,
  ...(temperature !== undefined && { temperature }),
  ...
}
```

`allTools` 的构造在 `claude.ts:1394`：

```js
// src/services/api/claude.ts:1385-1394
const extraToolSchemas = [...(options.extraToolSchemas ?? [])]
if (advisorModel) {
  // Server tools must be in the tools array by API contract.
  extraToolSchemas.push({ type: 'advisor_20260301', name: 'advisor', model: advisorModel } as ...)
}
const allTools = [...toolSchemas, ...extraToolSchemas]
```

注意注释「Server tools must be in the tools array by API contract」——**服务端托管工具（web search、advisor）也必须放进 tools 数组，这是 API 契约**，不是 prompt 文本。

### 1.2 单个工具的真实序列化结构

核心函数 `toolToAPISchema()`，`src/utils/api.ts:119`，返回类型是 `Anthropic.BetaToolUnion`。它拼出的对象结构（`api.ts:169-230`）：

```js
// src/utils/api.ts:169
base = {
  name: tool.name,
  description: await tool.prompt({ ... }),   // ← 描述来自 tool.prompt()，动态生成
  input_schema,                              // ← JSON Schema（下面讲怎么来的）
}
// 可选字段，条件叠加：
if (strictToolsEnabled && tool.strict && modelSupportsStructuredOutputs) base.strict = true
if (firstParty && fgts) base.eager_input_streaming = true
// per-request 覆盖层：
const schema = { name, description, input_schema,
  ...(base.strict && { strict: true }),
  ...(base.eager_input_streaming && { eager_input_streaming: true }) }
if (options.deferLoading) schema.defer_loading = true    // 工具搜索的延迟标记
if (options.cacheControl) schema.cache_control = options.cacheControl
```

**还原后的示例 payload（一个工具在 tools 数组里的样子）：**

```json
{
  "name": "Read",
  "description": "Reads a file from the local filesystem. You can access any file directly...\n\nUsage:\n- The file_path parameter must be an absolute path, not a relative path\n- By default, it reads up to 2000 lines starting from the beginning of the file\n...",
  "input_schema": {
    "type": "object",
    "properties": {
      "file_path": { "type": "string", "description": "..." },
      "offset": { "type": "number", "description": "..." },
      "limit": { "type": "number", "description": "..." }
    },
    "required": ["file_path"]
  },
  "eager_input_streaming": true
}
```

MCP 工具或延迟工具会多带 `"defer_loading": true`；结构化输出工具会多带 `"strict": true`；带缓存断点的工具多带 `"cache_control": {"type":"ephemeral"}`。

### 1.3 input_schema 从哪来：Zod → JSON Schema

`input_schema` 的来源在 `api.ts:157-161`：

```js
// src/utils/api.ts:157
let input_schema = (
  'inputJSONSchema' in tool && tool.inputJSONSchema
    ? tool.inputJSONSchema                    // MCP 工具：直接给 JSON Schema
    : zodToJsonSchema(tool.inputSchema)       // 内置工具：Zod → JSON Schema
) as Anthropic.Tool.InputSchema
```

转换函数极简，直接用 Zod v4 原生 `toJSONSchema`，`src/utils/zodToJsonSchema.ts:17-23`：

```js
// src/utils/zodToJsonSchema.ts
import { toJSONSchema, type ZodTypeAny } from 'zod/v4'
const cache = new WeakMap<ZodTypeAny, JsonSchema7Type>()   // 按引用身份缓存
export function zodToJsonSchema(schema: ZodTypeAny): JsonSchema7Type {
  const hit = cache.get(schema)
  if (hit) return hit
  const result = toJSONSchema(schema) as JsonSchema7Type
  cache.set(schema, result)
  return result
}
```

文件顶注释点出了性能约束：**`toolToAPISchema()` 每个 API 请求都对每个工具跑一次（每轮约 60–250 次）**，所以用 `WeakMap` 按 Zod 对象引用身份缓存（`zodToJsonSchema.ts:9-12`）。

工具接口定义在 `src/Tool.ts:394`：`readonly inputSchema: Input`（Zod），另有 `readonly inputJSONSchema?`（MCP 工具直接给 JSON Schema，`Tool.ts` 注释：不从 Zod 转）。

### 1.4 描述（description）的写法讲究

- **描述来自 `tool.prompt()`**（`api.ts:171`），不是硬编码字符串——是每个工具目录下 `prompt.ts` 里的一段函数，可根据运行时（PDF 是否支持、模型等）动态拼装。
- **一句话短描述 vs 完整描述**：`FileReadTool/prompt.ts:12` 有 `DESCRIPTION = 'Read a file from the local filesystem.'`（给 UI/搜索用的一行），而真正进 API 的是 `renderPromptTemplate()` 返回的长文（`prompt.ts:31-51`），带 `Usage:` 小节、逐条 bullet、能力边界说明。
- **`searchHint`**（`Tool.ts` 注释）：给 ToolSearch 关键词匹配用的「一行能力短语」，规范写死在类型注释里——**「3–10 words, no trailing period. Prefer terms not already in the tool name (e.g. 'jupyter' for NotebookEdit)」**。
- **TodoWrite 这类复杂工具**（`TodoWriteTool/prompt.ts`）描述是完整的「## When to Use / ## When NOT to Use / ## Examples」结构化长文，明确列「3 or more distinct steps」等触发条件——描述本身就是行为规约。

### 1.5 工具多了怎么控 token：ToolSearch + 延迟加载（defer_loading）

这是 ClaudeCode 的核心省 token 机制。原理：**默认工具正常带 schema 进 tools 数组；「延迟工具」只在数组里挂一个 `defer_loading: true` 的壳，API 会把 schema 从 prompt 里剥掉，模型看不到参数，需要时用 `ToolSearch` 工具按需拉取。**

哪些工具会被延迟，`src/tools/ToolSearchTool/prompt.ts:62-108` `isDeferredTool()`：
- **MCP 工具永远延迟**（`tool.isMcp === true`，工作流特定）
- `tool.shouldDefer === true` 的工具
- **永不延迟**：`alwaysLoad === true`、ToolSearch 自己（否则没法加载别的）、Brief/SendUserFile（通信通道要立即可用）

自动开关阈值（`src/utils/toolSearch.ts`）——**确切常量**：

```js
// src/utils/toolSearch.ts:49
const DEFAULT_AUTO_TOOL_SEARCH_PERCENTAGE = 10   // MCP 工具描述 token 超过上下文窗口 10% 就自动开
// src/utils/toolSearch.ts:100
const CHARS_PER_TOKEN = 2.5                       // token 计数 API 不可用时的字符回退估算
// src/utils/toolSearch.ts:104
function getAutoToolSearchTokenThreshold(model) {
  return Math.floor(getContextWindowForModel(model, betas) * (getAutoToolSearchPercentage()/100))
}
```

`ENABLE_TOOL_SEARCH` 环境变量控制模式（`toolSearch.ts:161-192`）：`true/auto:0` → 总是开（tst）；`auto`/`auto:1-99` → 阈值触发（tst-auto，默认 10%）；`false`/`auto:100` → 关（standard）。默认对 `haiku` 类模型不支持（`DEFAULT_UNSUPPORTED_MODEL_PATTERNS = ['haiku']`，`toolSearch.ts:204`）。

Beta header（`claude.ts:1177` 附近注释）：1P/Foundry 用 `advanced-tool-use`，Vertex/Bedrock 用 `tool-search-tool`，Bedrock 还得放 `extraBodyParams`。

**延迟工具怎么"告诉"模型它们存在**：只报名字、不报 schema。`ToolSearchTool/prompt.ts:35-42` `getToolLocationHint()`：
- 开 delta：`Deferred tools appear by name in <system-reminder> messages.`
- 未开：`Deferred tools appear by name in <available-deferred-tools> messages.`

`claude.ts:1331-1339` 拼这个块：
```js
content: `<available-deferred-tools>\n${deferredToolList}\n</available-deferred-tools>`
```
而 `formatDeferredToolLine()`（`prompt.ts:115-117`）**只输出 `tool.name`**——注释说明 searchHint 不渲染（A/B 实验无收益，已停）。

**ToolSearch 返回什么**（`ToolSearchTool/prompt.ts:44-51` 的工具自描述，也是给模型的说明）：

```
This tool takes a query, matches it against the deferred tool list, and returns the
matched tools' complete JSONSchema definitions inside a <functions> block. Once a
tool's schema appears in that result, it is callable exactly like any tool defined
at the top of the prompt.

Result format: each matched tool appears as one
<function>{"description": "...", "name": "...", "parameters": {...}}</function>
line inside the <functions> block — the same encoding as the tool list at the top of the prompt.

Query forms:
- "select:Read,Edit,Grep" — fetch these exact tools by name
- "notebook jupyter" — keyword search, up to max_results best matches
- "+slack send" — require "slack" in the name, rank by remaining terms
```

ToolSearch 参数默认 `max_results = 5`（`ToolSearchTool.ts:28-32`：`.default(5)`），内部是关键词打分（`ToolSearchTool.ts:266-289`，精确匹配 +3/+4/+2 的启发式，非真 BM25）。

### 1.6 缓存稳定性（省 token 的第二层：prompt cache）

`toolToAPISchema()` 有一层 session 级缓存 `getToolSchemaCache()`（`api.ts:147-152`），key 是 `tool.name` 或 `name:inputJSONSchema`。注释（`api.ts:136-146`）说明动机：**防止 GrowthBook A/B 中途翻转或 `tool.prompt()` 漂移 churning 掉序列化字节**——因为工具数组字节一变，服务端 prompt cache 就失效，一次能崩 5~7 万 token。`claude.ts:1461-1465` 还专门把 `defer_loading` 工具排除出 cache 检测哈希（API 会剥掉它们，不影响真实缓存 key）。

---

## 二、Codex（OpenAI Responses API）

### 2.1 也走 API 的 `tools` 字段

请求结构 `ResponsesApiRequest`，`codex-rs/codex-api/src/common.rs:216`：

```rust
pub struct ResponsesApiRequest {
    pub model: String,
    #[serde(skip_serializing_if = "String::is_empty")]
    pub instructions: String,           // ← system prompt（base_instructions）在这里
    pub input: Vec<ResponseItem>,       // ← 对话历史
    #[serde(skip_serializing_if = "Option::is_none")]
    pub tools: Option<Vec<serde_json::Value>>,   // ← 工具走这个独立数组
    pub tool_choice: String,            // "auto"
    pub parallel_tool_calls: bool,
    pub reasoning: Option<Reasoning>,
    pub store: bool,
    pub stream: bool,
    pub include: Vec<String>,           // ["reasoning.encrypted_content"]
    pub prompt_cache_key: Option<String>,
    pub text: Option<TextControls>,
    ...
}
```

**instructions（system prompt）和 tools 是两个字段，工具不进 prompt 文本。** 组装在 `codex-rs/core/src/client.rs:890`：

```rust
// codex-rs/core/src/client.rs:841
let tools = create_tools_json_for_responses_api(&prompt.tools)?;
...
// client.rs:890
let request = ResponsesApiRequest {
    model: model_info.slug.clone(),
    instructions,                       // base_instructions 文本
    input,
    tools,                              // Some(Vec<Value>)
    tool_choice: "auto".to_string(),
    parallel_tool_calls: prompt.parallel_tool_calls && !model_info.use_responses_lite,
    ...
};
```

`Prompt`（一次 turn 的 payload，`core/src/client_common.rs:18`）里 `tools: Vec<ToolSpec>` 和 `base_instructions: BaseInstructions` 也是分开的两个字段。

**唯一例外：responses_lite 模式**（`client.rs:842-861`）——此时工具不走 `tools` 字段，而是作为 `ResponseItem::AdditionalTools { role: "developer", tools }` 塞进 `input` 数组最前面（连同 base_instructions 也变成 developer message）。这是新模型的省 token 路径。

### 2.2 单个工具的序列化：ToolSpec 枚举

发给模型的类型是 `ToolSpec`，`codex-rs/tools/src/tool_spec.rs:16`，用 serde 的 `#[serde(tag = "type")]` 决定 `type` 字段：

```rust
// codex-rs/tools/src/tool_spec.rs:14
/// When serialized as JSON, this produces a valid "Tool" in the OpenAI Responses API.
#[derive(Debug, Clone, Serialize, PartialEq)]
#[serde(tag = "type")]
pub enum ToolSpec {
    #[serde(rename = "function")]  Function(ResponsesApiTool),
    #[serde(rename = "namespace")] Namespace(ResponsesApiNamespace),
    #[serde(rename = "tool_search")] ToolSearch { execution: String, description: String, parameters: JsonSchema },
    #[serde(rename = "web_search")]  WebSearch { external_web_access: Option<bool>, ... },
    #[serde(rename = "custom")]      Freeform(FreeformTool),   // apply_patch 用这个
}
```

`Function` 变体的结构 `ResponsesApiTool`，`codex-rs/tools/src/responses_api.rs:26`：

```rust
#[derive(Debug, Clone, Serialize, PartialEq)]
pub struct ResponsesApiTool {
    pub name: String,
    pub description: String,
    pub strict: bool,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub defer_loading: Option<bool>,      // 延迟加载标记
    pub parameters: JsonSchema,
    #[serde(skip)]
    pub output_schema: Option<Value>,     // 不发给模型（skip）
}
```

序列化就是 serde `to_value`，`tool_spec.rs:76-89`：

```rust
pub fn create_tools_json_for_responses_api(tools: &[ToolSpec]) -> Result<Vec<Value>, serde_json::Error> {
    let mut tools_json = Vec::new();
    for tool in tools {
        tools_json.push(serde_json::to_value(tool)?);
    }
    Ok(tools_json)
}
```

**还原后的示例 payload（一个 function 工具）：**

```json
{
  "type": "function",
  "name": "update_plan",
  "description": "Updates the task plan.\nProvide an optional explanation and a list of plan items, each with a step and status.\nAt most one step can be in_progress at a time.\n",
  "strict": false,
  "parameters": {
    "type": "object",
    "properties": {
      "explanation": { "type": "string", "description": "Optional explanation for this plan update." },
      "plan": {
        "type": "array",
        "description": "The list of steps",
        "items": {
          "type": "object",
          "properties": {
            "step":   { "type": "string", "description": "Task step text." },
            "status": { "type": "string", "enum": ["pending","in_progress","completed"], "description": "Step status." }
          },
          "required": ["step","status"],
          "additionalProperties": false
        }
      }
    },
    "required": ["plan"],
    "additionalProperties": false
  }
}
```

### 2.3 input schema 从哪来：手写 Rust 结构体，不是从类型 derive

关键区别：**Codex 的 JSON Schema 是手工用 `JsonSchema` 结构体拼出来的**，不是从 Rust 类型自动 derive。`JsonSchema` 定义在 `codex-rs/tools/src/json_schema.rs:39`，是一个刻意收窄到 OpenAI Structured Outputs 子集的结构体（注释 `json_schema.rs:12-17`：只支持 string/number/boolean/integer/object/array/null）。

每个工具一个 `*_spec.rs`，手写 `BTreeMap` 属性。`update_plan` 的例子，`codex-rs/core/src/tools/handlers/plan_spec.rs:7-58`：

```rust
pub fn create_update_plan_tool() -> ToolSpec {
    let plan_item_properties = BTreeMap::from([
        ("step".to_string(), JsonSchema::string(Some("Task step text.".to_string()))),
        ("status".to_string(), JsonSchema::string_enum(
            vec![json!("pending"), json!("in_progress"), json!("completed")],
            Some("Step status.".to_string()))),
    ]);
    ...
    ToolSpec::Function(ResponsesApiTool {
        name: "update_plan".to_string(),
        description: r#"Updates the task plan.
Provide an optional explanation and a list of plan items, each with a step and status.
At most one step can be in_progress at a time.
"#.to_string(),
        strict: false,
        defer_loading: None,
        parameters: JsonSchema::object(properties, Some(vec!["plan".to_string()]), Some(false.into())),
        output_schema: None,
    })
}
```

用 `BTreeMap`（有序 map）而非 `HashMap` 很关键——**保证 JSON 属性顺序稳定**，序列化字节确定 → prompt cache 稳定（对应 CC 的 WeakMap 缓存，Codex 靠确定性排序达成同一目的）。

MCP 工具走另一条：`parse_mcp_tool()` 把 MCP 的 JSON Schema 解析进 `ToolDefinition`（`tool_definition.rs:5`），再 `tool_definition_to_responses_api_tool()`（`responses_api.rs:127`）转 `ResponsesApiTool`。

### 2.4 描述写法讲究：内联默认值与范围

Codex 的描述是硬编码 Rust 字符串，风格是**极简 + 参数默认值/范围直接写进 description**。看 shell 工具 `shell_spec.rs:26-56`：

```rust
("cmd", JsonSchema::string(Some("Shell command to execute.".to_string()))),
("workdir", JsonSchema::string(Some("Working directory for the command. Defaults to the turn cwd.".to_string()))),
("tty", JsonSchema::boolean(Some("True allocates a PTY for the command; false or omitted uses plain pipes.".to_string()))),
("yield_time_ms", JsonSchema::number(Some(
    "Wait before yielding output. Defaults to 10000 ms; effective range is 250-30000 ms.".to_string()))),
("max_output_tokens", JsonSchema::number(Some(
    "Output token budget. Defaults to 10000 tokens; larger requests may be capped by policy.".to_string()))),
```

**确切常量都写在字符串里给模型看**：yield 默认 10000ms、范围 250–30000ms；输出预算默认 10000 tokens。这跟 CC 「description 是完整行为规约长文」的风格明显不同——Codex 更像 API doc 注释。

### 2.5 特殊工具类型：freeform（grammar）而非 JSON

`apply_patch` 不是 JSON function，而是 `ToolSpec::Freeform`（`type: "custom"`），带一个 lark 文法。`apply_patch_spec.rs:20-28`：

```rust
ToolSpec::Freeform(FreeformTool {
    name: "apply_patch".to_string(),
    description: "Use the `apply_patch` tool to edit files. This is a FREEFORM tool, so do not wrap the patch in JSON.".to_string(),
    format: FreeformToolFormat {
        r#type: "grammar".to_string(),
        syntax: "lark".to_string(),
        definition,   // = apply_patch.lark 文法全文
    },
})
```

`models.json` 里 `"apply_patch_tool_type": "freeform"`（`models-manager/models.json:8` 等）决定用这个。模型直接吐补丁文本，服务端按 lark 文法解析，**省掉了 JSON 转义 diff 的大量 token**。ClaudeCode 没有对应物（FileEdit 仍是 JSON 工具）。

### 2.6 工具多了怎么控 token：三招

**招 1 — tool_search（对应 CC 的 ToolSearch）**：`ToolSpec::ToolSearch`，`tool_search_spec.rs:49-61`。描述里点明用的是 **BM25**：

```rust
let description = format!(
    "# Tool discovery\n\nSearches over deferred tool metadata with BM25 and exposes matching \
     tools for the next model call.\n\nYou have access to tools from the following sources:\n\
     {source_descriptions}\nSome of the tools may not have been provided to you upfront, and you \
     should use this tool (`{TOOL_SEARCH_TOOL_NAME}`) to search for the required tools. For MCP \
     tool discovery, always use `{TOOL_SEARCH_TOOL_NAME}` instead of `list_mcp_resources` ...");
```

参数只有 `query`（必填）和 `limit`。**确切常量 `TOOL_SEARCH_DEFAULT_LIMIT = 8`**（`codex-rs/tools/src/tool_discovery.rs:7`），用在 `tool_search.rs:79/137`。对比 CC 的 `max_results = 5`。

**招 2 — defer_loading**：`into_deferred()`（`tool_definition.rs:21-25`）把 `output_schema = None; defer_loading = true`；`tool_search.rs`（tools crate）里的 `from_spec` 也对延迟工具做同样处理。可见工具在 `tools` 数组里只留壳，schema 进 BM25 索引，命中才展开。

**招 3 — namespace 分组**：`ResponsesApiNamespace`（`responses_api.rs:52`）把一组工具收进一个 `namespace` 条目（`{type:"namespace", name, description, tools:[...]}`），`coalesce_loadable_tool_specs()`（`responses_api.rs:77`）合并同名命名空间。减少顶层条目数。

**招 4（最激进）— code_mode**：`models.json` 里 `"tool_mode": "code_mode_only"`（gpt-5.2 等，`models.json:20/133`）。此时工具不再逐个以 JSON function spec 呈现，而是转成一套 TypeScript API 让模型**写代码调用工具**（`codex-rs/tools/src/code_mode.rs`，`tool_spec_to_code_mode_tool_definition()` @55）。一大批工具压成一份 TS 类型声明，token 省得比 defer_loading 更狠。ClaudeCode 无此机制。

每个 turn 重算可见工具集在 `core/src/tools/spec_plan.rs:159` `build_tool_router()` → `build_model_visible_specs_and_registry()`（@234），只把 `exposure.is_direct()` 的工具放进 `tools` 数组，Deferred/Hidden 的不进。

### 2.7 注意：`core/*.md` 里那几个 `*_prompt.md` 是死文件

侦察地图已警告：`gpt_5_codex_prompt.md` 等看着像 system prompt 但没有 Rust include 它们。真 prompt 是 `models-manager/prompt.md`（275 行），由 `model_info.rs:17 BASE_INSTRUCTIONS = include_str!("../prompt.md")` 载入。**prompt.md 里只是"提到"工具用法（如 `apply_patch`、`update_plan` 的调用范例、shell 指南），不含工具 schema**——schema 全走 API tools 字段。例如 `prompt.md:132` 只给了 apply_patch 的一个 JSON 调用示例，`prompt.md:258` 有 `# Tool Guidelines` 讲怎么用 shell，但没有参数 schema。

---

## 三、对比：两者的取舍差异

| 维度 | ClaudeCode | Codex |
|---|---|---|
| 传输通道 | Anthropic Messages API 顶层 `tools` 字段 | OpenAI Responses API 顶层 `tools` 字段（lite 模式退化成 `input` 里的 developer message） |
| schema 来源 | **Zod → JSON Schema 自动转**（`zod/v4` 原生 `toJSONSchema`，`zodToJsonSchema.ts:20`） | **手写 `JsonSchema` 结构体**（`json_schema.rs`，每个 `*_spec.rs` 手拼 BTreeMap） |
| 单工具结构 | `{name, description, input_schema, strict?, eager_input_streaming?, defer_loading?, cache_control?}` | `{type, name, description, strict, parameters, defer_loading?}`（type 区分 function/namespace/tool_search/web_search/custom） |
| description 来源 | 动态 `tool.prompt()`，长文行为规约（Usage/When to use/Examples） | 硬编码 Rust 字符串，极简，默认值与范围内联进参数 description |
| 缓存稳定手段 | 显式 WeakMap（按 Zod 引用）+ session 级 toolSchemaCache（按 name），防 A/B 翻转 churning 字节 | BTreeMap 有序序列化 → 天然确定性字节，靠"每 turn 重建但结果稳定"实现 |
| 省 token 主机制 | ToolSearch + `defer_loading`；自动阈值 = 上下文窗口 **10%**（`DEFAULT_AUTO_TOOL_SEARCH_PERCENTAGE`） | tool_search(BM25) + `defer_loading` + namespace + **code_mode**（tools 当代码调） |
| 工具搜索默认返回条数 | `max_results = 5`（`ToolSearchTool.ts:31`） | `TOOL_SEARCH_DEFAULT_LIMIT = 8`（`tool_discovery.rs:7`） |
| 延迟工具如何告知模型 | 只报名字，`<system-reminder>` 或 `<available-deferred-tools>` 块，schema 用 `<functions>` 块回传 | 只报元数据进 BM25 索引，命中才展开 spec |
| 特殊工具形态 | 全部 JSON schema（含 FileEdit） | `apply_patch` 用 freeform/lark 文法（`type:"custom"`），省 diff 转义 token |
| 服务端托管工具 | advisor/web search 直接进 tools 数组（"API contract"） | web_search 是 `ToolSpec::WebSearch` 变体（hosted） |

**为什么这样取舍：**

1. **语言与生态决定 schema 生成方式。** ClaudeCode 是 TS，Zod 本就是它定义/校验工具输入的运行时 schema，顺手 `toJSONSchema` 复用一份，零维护成本；代价是要 WeakMap 缓存压转换开销（每轮 60–250 次）。Codex 是 Rust，没有等价的"运行时 schema 即 JSON Schema"库，索性手写一个收窄的 `JsonSchema` 结构体——好处是**精确贴合 OpenAI Structured Outputs 子集、序列化字节完全可控**（BTreeMap 有序 → 无需额外缓存层就 cache 稳定）。

2. **描述哲学不同。** CC 把 description 当「模型行为规约」（TodoWrite 的 When/When NOT/Examples 长文，本质是 prompt engineering 塞进工具描述）；Codex 把 description 当「API 文档」（一句话 + 默认值/范围内联），更多行为约束放进独立的 `prompt.md` 系统提示。前者工具自解释性强、可独立演化，后者 prompt 集中、工具描述省 token。

3. **省 token 路线趋同但 Codex 更激进。** 两家都收敛到「延迟加载 + 搜索式按需拉取 schema」这一模式（说明这是当前控制工具 token 的主流解法），且都用类似的 `defer_loading` 字段名（可能反映 API 层的共识）。但 Codex 多两招 CC 没有的：**namespace 分组**和 **code_mode（把整批工具压成一份 TS API 让模型写代码调用）**——后者是数量级级别的 token 削减，也解释了为何 Codex 对 gpt-5.2 直接 `tool_mode: "code_mode_only"`。CC 的对应侧重点在 **prompt cache 稳定性**（sticky beta header 闩锁、defer_loading 排除出 cache 哈希），因为 Anthropic 侧 tool 数组一变就崩 5–7 万 token 缓存，代价极高。

4. **freeform/grammar 是 Codex 独有的结构性省 token。** apply_patch 用 lark 文法让模型吐纯文本补丁，绕开 JSON 里对多行 diff 的转义膨胀；CC 坚持全 JSON schema（一致性优先，代价是 diff 类工具输入更啰嗦）。

---

## 四、关键文件:行号索引（备查）

ClaudeCode：
- 最终请求体组装：`src/services/api/claude.ts:1697-1720`
- allTools 构造：`src/services/api/claude.ts:1385-1394`
- 单工具序列化 `toolToAPISchema`：`src/utils/api.ts:119-260`
- Zod→JSON Schema：`src/utils/zodToJsonSchema.ts:17-23`
- Tool 接口（inputSchema/inputJSONSchema/searchHint）：`src/Tool.ts:362-404`
- 工具描述示例：`src/tools/FileReadTool/prompt.ts:12/31-51`、`src/tools/TodoWriteTool/prompt.ts:3-`
- ToolSearch 判定与说明：`src/tools/ToolSearchTool/prompt.ts:27-121`（`isDeferredTool` @62、`getPrompt` @119）
- 阈值常量：`src/utils/toolSearch.ts:49`(10%)、`:100`(2.5)、`:161-192`(模式)、`:204`(haiku 不支持)
- ToolSearch 参数默认：`src/tools/ToolSearchTool/ToolSearchTool.ts:28-32`(max_results=5)
- 延迟工具告知：`src/services/api/claude.ts:1331-1339`
- schema 缓存动机：`src/utils/api.ts:136-146`、`src/utils/zodToJsonSchema.ts:9-12`

Codex：
- 请求结构 `ResponsesApiRequest`：`codex-rs/codex-api/src/common.rs:216-238`
- 请求组装：`codex-rs/core/src/client.rs:833-905`（tools json @841、request @890、lite 分支 @842-861）
- `ToolSpec` 枚举 + 序列化：`codex-rs/tools/src/tool_spec.rs:14-89`
- `ResponsesApiTool`/`FreeformTool`/`Namespace`：`codex-rs/tools/src/responses_api.rs:12-136`
- `JsonSchema` 结构体：`codex-rs/tools/src/json_schema.rs:39-77`
- `ToolDefinition` + `into_deferred`：`codex-rs/tools/src/tool_definition.rs:6-25`
- `Prompt`（tools + base_instructions 分离）：`codex-rs/core/src/client_common.rs:18-36`
- 每 turn 可见工具集：`codex-rs/core/src/tools/spec_plan.rs:159-260`
- update_plan spec（手写 schema 范例）：`codex-rs/core/src/tools/handlers/plan_spec.rs:7-58`
- shell spec（内联默认值/范围）：`codex-rs/core/src/tools/handlers/shell_spec.rs:26-56`
- apply_patch freeform/lark：`codex-rs/core/src/tools/handlers/apply_patch_spec.rs:8-28`
- tool_search spec（BM25）：`codex-rs/core/src/tools/handlers/tool_search_spec.rs:7-62`
- `TOOL_SEARCH_DEFAULT_LIMIT = 8`：`codex-rs/tools/src/tool_discovery.rs:7`
- code_mode：`codex-rs/tools/src/code_mode.rs`；`models.json:20/133`(`tool_mode`)、`:8/121`(`apply_patch_tool_type`)
- 真 system prompt（不含 schema）：`codex-rs/models-manager/prompt.md`，载入 `models-manager/src/model_info.rs:17`
