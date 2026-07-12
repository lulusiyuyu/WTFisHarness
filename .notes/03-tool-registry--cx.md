# Codex — Tool Registry（工具注册表）源码笔记

> 仓库根：`/home/lsy/project_set/playground/WTFisHarness/codex-src`
> 本文所有 `路径:行号` 以 `codex-src/` 为基准。

---

## 0. 一句话结论

Codex 的工具层是**手写 JSON Schema builder + trait object 运行时 + 每个 turn 重新计算一次的可见工具集**。
没有任何宏魔法（没有 `#[tool]` 派生宏、没有 `schemars` 派生工具 schema、没有 `inventory`/`linkme` 之类的编译期注册表）——工具清单就是 `spec_plan.rs` 里一长串命令式的 `if ... { planned_tools.add(XxxHandler) }`。

真正的设计精华在三处：**四档 `ToolExposure` 可见性**、**BM25 驱动的 `tool_search` 渐进式披露**、以及 **一个工具输出有四张脸（模型 / 日志 / hook / code-mode）**。

---

## 1. 两层 crate 分工

| crate | 职责 |
|---|---|
| `codex-rs/tools/`（crate 名 `codex_tools`） | **类型 / schema / 序列化层**，不含业务逻辑。可被 core 之外的 crate 复用。 |
| `codex-rs/core/src/tools/` | **注册 + 路由 + 执行 + 审批 + hook + 遥测** |

`codex-rs/tools/src/lib.rs:1-21` 列出了 tools crate 的全部模块：

```rust
// codex-rs/tools/src/lib.rs:1
//! Shared tool definitions and Responses API tool primitives that can live
//! outside `codex-core`.

mod code_mode;
mod dynamic_tool;
mod function_call_error;
mod image_detail;
mod json_schema;
mod mcp_tool;
mod request_plugin_install;
mod response_history;
mod responses_api;
mod tool_call;
mod tool_config;
mod tool_definition;
mod tool_discovery;
mod tool_executor;
mod tool_output;
mod tool_payload;
mod tool_search;
mod tool_spec;
```

`codex-rs/tools/src/lib.rs:1-21`

core 侧的模块清单在 `codex-rs/core/src/tools/mod.rs:1-17`（`approvals / code_mode / context / events / handlers / hook_names / hosted_spec / lifecycle / network_approval / orchestrator / parallel / registry / router / runtimes / sandboxing / spec_plan / tool_dispatch_trace`）。

---

## 2. `ToolSpec` —— 真正发给模型的东西

```rust
// codex-rs/tools/src/tool_spec.rs:13
/// When serialized as JSON, this produces a valid "Tool" in the OpenAI
/// Responses API.
#[derive(Debug, Clone, Serialize, PartialEq)]
#[serde(tag = "type")]
pub enum ToolSpec {
    #[serde(rename = "function")]
    Function(ResponsesApiTool),
    #[serde(rename = "namespace")]
    Namespace(ResponsesApiNamespace),
    #[serde(rename = "tool_search")]
    ToolSearch {
        execution: String,
        description: String,
        parameters: JsonSchema,
    },
    #[serde(rename = "web_search")]
    WebSearch { /* external_web_access, indexed_web_access, filters, user_location, ... */ },
    #[serde(rename = "custom")]
    Freeform(FreeformTool),
}
```

`codex-rs/tools/src/tool_spec.rs:13-51`

五种工具形态：
1. **Function** — 普通 JSON function call。
2. **Namespace** — 二级命名空间（`ResponsesApiNamespace { name, description, tools: Vec<ResponsesApiNamespaceTool> }`，`codex-rs/tools/src/responses_api.rs:52-56`）。**所有 MCP 工具都走这条路**。
3. **ToolSearch** — 延迟工具的检索入口（`execution: "client"`）。
4. **WebSearch** — 服务端托管工具，不在本地执行。
5. **Freeform** — `type: "custom"`，带语法（lark 文法）而非 JSON schema。`apply_patch` 用这个。

### `ResponsesApiTool` —— 一个惊人的细节

```rust
// codex-rs/tools/src/responses_api.rs:25
#[derive(Debug, Clone, Serialize, PartialEq)]
pub struct ResponsesApiTool {
    pub name: String,
    pub description: String,
    /// TODO: Validation. When strict is set to true, the JSON schema,
    /// `required` and `additional_properties` must be present. All fields in
    /// `properties` must be present in `required`.
    pub strict: bool,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub defer_loading: Option<bool>,
    pub parameters: JsonSchema,
    #[serde(skip)]
    pub output_schema: Option<Value>,
}
```

`codex-rs/tools/src/responses_api.rs:25-38`

两个关键点：

- **`output_schema` 上有 `#[serde(skip)]`** —— 它**永远不会被发给模型**。那它是干嘛的？答案见 §9（code-mode 用它渲染 TypeScript 返回类型）。所以像 `unified_exec_output_schema()`（`codex-rs/core/src/tools/handlers/shell_spec.rs:261-293`）那个精心写的 output schema，在 Direct 模式下模型是看不到的。
- **`strict` 恒为 `false`**：唯一的构造入口把它写死：

```rust
// codex-rs/tools/src/responses_api.rs:127
pub fn tool_definition_to_responses_api_tool(tool_definition: ToolDefinition) -> ResponsesApiTool {
    ResponsesApiTool {
        name: tool_definition.name,
        description: tool_definition.description,
        strict: false,
        defer_loading: tool_definition.defer_loading.then_some(true),
        parameters: tool_definition.input_schema,
        output_schema: tool_definition.output_schema,
    }
}
```

`codex-rs/tools/src/responses_api.rs:127-136`。全仓 grep 内置工具的 spec 也都是 `strict: false`（如 `shell_spec.rs:99`、`plan_spec.rs:49`）。**Codex 完全不用 OpenAI Structured Outputs 的 strict function calling。** 那个 TODO 从未兑现。

---

## 3. Schema 用什么描述？——手写的 Rust struct，不是派生宏

```rust
// codex-rs/tools/src/json_schema.rs:39
/// Generic JSON-Schema subset needed for our tool definitions.
#[derive(Debug, Clone, Default, Serialize, Deserialize, PartialEq)]
pub struct JsonSchema {
    #[serde(rename = "$ref", skip_serializing_if = "Option::is_none")]
    pub schema_ref: Option<String>,
    #[serde(rename = "type", skip_serializing_if = "Option::is_none")]
    pub schema_type: Option<JsonSchemaType>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub description: Option<String>,
    /// Responses-only marker for reviewed encrypted tool parameters.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub encrypted: Option<bool>,
    #[serde(rename = "enum", skip_serializing_if = "Option::is_none")]
    pub enum_values: Option<Vec<JsonValue>>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub items: Option<Box<JsonSchema>>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub properties: Option<BTreeMap<String, JsonSchema>>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub required: Option<Vec<String>>,
    #[serde(rename = "additionalProperties", skip_serializing_if = "Option::is_none")]
    pub additional_properties: Option<AdditionalProperties>,
    #[serde(rename = "anyOf", skip_serializing_if = "Option::is_none")]
    pub any_of: Option<Vec<JsonSchema>>,
    // oneOf / allOf / $defs / definitions ...
}
```

`codex-rs/tools/src/json_schema.rs:39-74`

支持的原始类型只有 7 个（`JsonSchemaPrimitiveType`，`json_schema.rs:19-29`）：`string / number / boolean / integer / object / array / null`。注释明确说这是"OpenAI Structured Outputs 支持的 JSON Schema 子集"（`json_schema.rs:14-18`）。

构造靠 builder 方法（`json_schema.rs:76-166`）：`JsonSchema::string(desc)` / `::number` / `::boolean` / `::integer` / `::null` / `::array(items, desc)` / `::object(properties, required, additional_properties)` / `::string_enum(values, desc)` / `::any_of` / `::one_of` / `::all_of` / `::with_encrypted()`。

**内置工具的 schema 就是把 `BTreeMap<String, JsonSchema>` 一个个手填出来**。例如 `update_plan`：

```rust
// codex-rs/core/src/tools/handlers/plan_spec.rs:7
pub fn create_update_plan_tool() -> ToolSpec {
    let plan_item_properties = BTreeMap::from([
        ("step".to_string(), JsonSchema::string(Some("Task step text.".to_string()))),
        ("status".to_string(), JsonSchema::string_enum(
            vec![json!("pending"), json!("in_progress"), json!("completed")],
            Some("Step status.".to_string()),
        )),
    ]);
    // ...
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

`codex-rs/core/src/tools/handlers/plan_spec.rs:7-58`

> 注意：仓库里**确实**有 `schemars::JsonSchema` derive，但那是给 `app-server` 的 JSON-RPC 协议类型和 rollout 落盘类型用的（如 `protocol/src/protocol.rs:3334` `RolloutLine`），**不是给模型的工具 schema**。两条路完全独立，别搞混。

### 用 `BTreeMap` 而不是 `HashMap` 的意义

`properties: Option<BTreeMap<String, JsonSchema>>`（`json_schema.rs:56`）——有序 map 保证**序列化出的 JSON 属性顺序确定**，这对 prompt caching 很重要（同样的工具集必须产出字节级相同的 JSON）。

---

## 4. 外部 Schema 的清洗与压缩（MCP / dynamic 工具）

内置工具的 schema 是可信的；MCP server 和 dynamic tool 传来的 schema 是野的，必须过一道流水线：

```rust
// codex-rs/tools/src/json_schema.rs:188
/// Parse the tool `input_schema` or return an error for invalid schema.
pub fn parse_tool_input_schema(input_schema: &JsonValue) -> Result<JsonSchema, serde_json::Error> {
    let mut input_schema = prepare_tool_input_schema(input_schema);
    compact_large_tool_schema(&mut input_schema);
    deserialize_tool_input_schema(input_schema)
}

fn prepare_tool_input_schema(input_schema: &JsonValue) -> JsonValue {
    let mut input_schema = input_schema.clone();
    sanitize_json_schema(&mut input_schema);
    prune_unreachable_definitions(&mut input_schema);
    input_schema
}
```

`codex-rs/tools/src/json_schema.rs:188-207`

### 4.1 Sanitize（`json_schema.rs:466-544`）

- JSON Schema 的布尔形式 `true`/`false` → 强转成 `{"type":"string"}`（`:473-476`）
- `const` → 折叠成单值 `enum`（`:505-507`）
- 没有 `type` 但有 `properties`/`required`/`additionalProperties` → 推断为 `object`；有 `items`/`prefixItems` → `array`；有 `enum`/`format` → `string`；有 `minimum`/`maximum`/... → `number`；**都没有 → `map.clear()` 变成空 schema**（`:516-537`）
- `object` 缺 `properties` → 补 `{}`；`array` 缺 `items` → 补 `{"type":"string"}`（`ensure_default_children_for_schema_types`，`:569-583`）
- 单例 `null` 类型直接报错（`singleton_null_schema_error`，`:795-800`）

### 4.2 Prune（`json_schema.rs:593-602`）

`prune_unreachable_definitions` —— 从根开始收集所有 `$ref`，删掉 `$defs`/`definitions` 里没被引用的条目。注释说得很直白："避免为工具 schema 从未引用的定义发 token"。`parse_local_definition_ref`（`:702-720`）用 `jsonptr` 解析 JSON pointer，支持 `#/$defs/User/properties/name` 这种嵌套 ref（保持父定义可达）。

### 4.3 Compact —— 递进式有损压缩 ★

```rust
// codex-rs/tools/src/json_schema.rs:220
// Use compact normalized JSON bytes as a cheap local proxy for the 1k-token
// schema budget.
const MAX_COMPACT_TOOL_SCHEMA_BYTES: usize = 5_000;
const MAX_COMPACT_TOOL_SCHEMA_DEPTH: usize = 3;

/// Shrink unusually large tool schemas while preserving the top-level argument
/// surface. Compaction is best-effort rather than a hard cap: it runs only
/// after schema sanitization/pruning and applies increasingly lossy passes
/// while the schema remains over budget.
fn compact_large_tool_schema(value: &mut JsonValue) {
    for pass in LARGE_SCHEMA_COMPACTION_PASSES {
        if compact_schema_fits_budget(value) {
            break;
        }
        pass(value);
    }
}

const LARGE_SCHEMA_COMPACTION_PASSES: &[LargeSchemaCompactionPass] = &[
    strip_schema_descriptions,
    drop_schema_definitions,
    collapse_deep_schema_objects_from_root,
    prune_schema_compositions,
];
```

`codex-rs/tools/src/json_schema.rs:220-245`

**预算 5000 字节 = ~1k token 的粗略代理**（注释原话）。超预算时按顺序施加四道越来越狠的有损 pass：

1. `strip_schema_descriptions`（`:306`）—— 递归删掉所有 `description`
2. `drop_schema_definitions`（`:364`）—— 先把所有本地 `$ref` 改写成 `{}`（`rewrite_definition_refs_to_empty_schemas`，`:376`，注释说这样下游行为不依赖 parser 如何处理悬空 ref），再删 `$defs`/`definitions`
3. `collapse_deep_schema_objects_from_root`（`:247`）—— 深度 ≥ 3 且是"复杂对象"的节点整个塌成 `{}`
4. `prune_schema_compositions`（`:423`）—— 带 `anyOf`/`oneOf`/`allOf` 的节点整个塌成 `{}`

每一步之后重新算 `compact_normalized_schema_len`（`:255`，序列化成 `JsonSchema` 再 `to_vec` 量字节数），够小就停。

> 这是本仓库对"MCP 工具 schema 爆炸"这一现实问题的直接工程回应。另有 `parse_tool_input_schema_without_compaction`（`:196`）给可信 schema 用。

---

## 5. 工具粒度与全部内置工具清单

**约定：`core/src/tools/handlers/` 下，一个工具一对文件 —— `xxx_spec.rs`（给模型的 schema）+ `xxx.rs`（handler 实现）。**（模块清单：`codex-rs/core/src/tools/handlers/mod.rs:1-38`）

内置工具（从 `spec_plan.rs:8-55` 的 `use` 块 + `add_tool_sources` 读出来）：

| 组 | 工具 | 位置 |
|---|---|---|
| Shell | `exec_command`（unified exec, PTY）、`write_stdin`、`shell_command`（legacy） | `shell_spec.rs:21/110/154` |
| 编辑 | `apply_patch`（Freeform + lark 文法） | `apply_patch_spec.rs:9` |
| 计划 | `update_plan` | `plan_spec.rs:7` |
| 上下文自管 | `new_context_window`、`get_context_remaining` | `new_context_window_spec.rs` / `get_context_remaining_spec.rs` |
| 感知 | `view_image`、`current_time`、`sleep` | `view_image_spec.rs` 等 |
| 权限 | `request_permissions`、`request_user_input` | `shell_spec.rs:224` / `request_user_input_spec.rs` |
| 插件 | `list_available_plugins_to_install`、`request_plugin_install` | `list_available_plugins_to_install_spec.rs` / `request_plugin_install_spec.rs` |
| MCP | `list_mcp_resources`、`list_mcp_resource_templates`、`read_mcp_resource` + 每个 MCP 工具 | `mcp_resource_spec.rs` / `mcp.rs` |
| 子 agent v1 | `spawn_agent`、`send_input`、`resume_agent`、`wait_agent`、`close_agent` | `multi_agents_spec.rs` |
| 子 agent v2 | `spawn_agent`、`send_message`、`followup_task`、`wait_agent`、`interrupt_agent`、`list_agents` | `multi_agents_v2/` |
| Agent Jobs | `spawn_agents_on_csv`、`report_agent_job_result` | `agent_jobs_spec.rs` |
| 发现 | `tool_search` | `tool_search_spec.rs:7` |
| Code Mode | `exec`、`wait` | `code-mode-protocol/src/lib.rs:45` |
| 托管 | `web_search` | `hosted_spec.rs:14` |
| 其他 | `wait_for_environment`、`test_sync_tool` | `wait_for_environment.rs` / `test_sync_spec.rs` |

**粒度观察**：工具粒度偏"粗"，一个工具承担一个完整的语义动作。没有把 `read_file`/`write_file`/`list_dir` 单独拆成工具——统统走 shell。文件编辑只有一个 `apply_patch`。这跟"给模型一台电脑而不是一堆 API"的哲学一致。

---

## 6. `ToolExposure` —— 四档可见性（核心抽象）★

```rust
// codex-rs/tools/src/tool_executor.rs:13
/// Controls where a tool is exposed to the model.
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum ToolExposure {
    /// Include this tool in the initial model-visible tool list.
    ///
    /// When code mode is enabled, this tool is also available as a nested
    /// code-mode tool.
    Direct,

    /// Register this tool for later discovery, but omit it from the initial
    /// model-visible tool list. Deferred tools must provide search metadata via
    /// [`ToolExecutor::search_info`]. The default implementation derives
    /// metadata from function and namespace specs.
    Deferred,

    /// Include this tool in the initial model-visible tool list only.
    ///
    /// In code-mode-only sessions, this keeps the tool callable as a normal
    /// model tool while excluding it from the nested code-mode tool surface.
    DirectModelOnly,

    /// Keep this tool registered for dispatch without exposing it to the model.
    Hidden,
}
```

`codex-rs/tools/src/tool_executor.rs:13-36`

四档正交地解决了四个真实问题：
- **`Direct`** —— 正常。
- **`Deferred`** —— 注册但不发给模型，靠 `tool_search` 现场捞出来（§8）。MCP 工具的主力形态。
- **`DirectModelOnly`** —— 发给模型但**不进 code-mode 的 JS 沙箱**。例：`request_user_input`（`spec_plan.rs:716-722`）、`new_context_window`（`:729`）——这些工具需要跟宿主交互，在 V8 isolate 里没意义。
- **`Hidden`** —— **注册可 dispatch，但模型看不见**。典型用法：unified exec 开启时，legacy `shell_command` 仍然以 Hidden 注册：

```rust
// codex-rs/core/src/tools/spec_plan.rs:655
ConfigShellToolType::UnifiedExec => {
    planned_tools.add(ExecCommandHandler::new(...));
    planned_tools.add(WriteStdinHandler);

    // Keep the legacy shell tool registered while unified exec is
    // model-visible.
    planned_tools.add_dispatch_only(ShellCommandHandler::new(shell_command_options));
}
```

`codex-rs/core/src/tools/spec_plan.rs:655-670`（`add_dispatch_only` = `add_with_exposure(handler, ToolExposure::Hidden)`，`spec_plan.rs:129-134`）

——这样老会话 resume 或模型"记性好"仍然调 `shell_command` 时不会炸。

可见性可以被**装饰器**覆写，不用改 handler 本身：

```rust
// codex-rs/core/src/tools/registry.rs:238
pub(crate) fn override_tool_exposure(
    handler: Arc<dyn CoreToolRuntime>,
    exposure: ToolExposure,
) -> Arc<dyn CoreToolRuntime> {
    if handler.exposure() == exposure {
        return handler;
    }
    Arc::new(ExposureOverride { handler, exposure })
}
```

`codex-rs/core/src/tools/registry.rs:238-247`，`ExposureOverride` 结构体在 `:249-320`（全量转发所有 trait 方法，只改 `exposure()`）。

同样的装饰器手法还用在 namespace 覆写上：`MultiAgentV2NamespaceOverride`（`spec_plan.rs:1056-1104`）把一个 Function spec 包成 Namespace spec。

---

## 7. 两个 trait：`ToolExecutor` 与 `CoreToolRuntime`

```rust
// codex-rs/tools/src/tool_executor.rs:44
/// Shared runtime contract for model-visible tools.
///
/// Implementations keep the model-visible spec tied to the executable runtime.
/// Host crates can layer routing, hooks, telemetry, or other orchestration on
/// top without reopening the spec/runtime split.
pub trait ToolExecutor<Invocation>: Send + Sync {
    /// The concrete tool name handled by this runtime instance.
    fn tool_name(&self) -> ToolName;

    fn spec(&self) -> ToolSpec;

    fn exposure(&self) -> ToolExposure {
        ToolExposure::Direct
    }

    fn search_info(&self) -> Option<ToolSearchInfo> {
        let spec = self.spec();
        ToolSearchInfo::from_tool_spec(spec, /*source_info*/ None)
    }

    fn supports_parallel_tool_calls(&self) -> bool {
        false
    }

    fn handle(&self, invocation: Invocation) -> ToolExecutorFuture<'_>;
}
```

`codex-rs/tools/src/tool_executor.rs:44-69`

**关键设计**：spec 和 runtime 绑在同一个对象上（`fn spec()` 和 `fn handle()` 在同一个 trait）。想加工具，就实现这个 trait —— schema 和实现不可能漂移。

core 侧扩展出 `CoreToolRuntime`（`codex-rs/core/src/tools/registry.rs:48-145`），额外挂上 core 特有的能力：
- `matches_kind(&ToolPayload) -> bool` —— payload 类型校验（默认接受 `Function` 和 `ToolSearch`）
- `waits_for_runtime_cancellation() -> bool` —— 取消时是否等 handler 收尾
- `telemetry_tags()` —— OTel 标签
- `pre_tool_use_payload()` / `post_tool_use_payload()` / `with_updated_hook_input()` —— hook 契约（hook 可以**改写工具参数**）
- `create_diff_consumer()` —— 消费流式的参数 diff（边接收边出事件，比如 apply_patch 边流边显示 diff）

`ToolName` 本身是 `{name, namespace: Option<String>}`（`codex-rs/protocol/src/tool_name.rs:9-12`）。扁平化时**直接拼接，无分隔符**：

```rust
// codex-rs/core/src/tools/mod.rs:37
/// Legacy boundaries such as hook payloads, telemetry tags, and Responses tool
/// names still require a single flattened string. Keep comparisons and sorting
/// on `ToolName` itself; use this only when crossing those boundaries.
pub(crate) fn flat_tool_name(tool_name: &ToolName) -> Cow<'_, str> {
    match tool_name.namespace.as_deref() {
        Some(namespace) => {
            let mut name = String::with_capacity(namespace.len() + tool_name.name.len());
            name.push_str(namespace);
            name.push_str(&tool_name.name);
            Cow::Owned(name)
        }
        None => Cow::Borrowed(tool_name.name.as_str()),
    }
}
```

`codex-rs/core/src/tools/mod.rs:37-50` —— 分隔符（如 `__`）是 namespace 字符串自带的（见 §10 MCP 命名）。

---

## 8. 注册表与"每个 turn 重算一次"的可见工具集

### 8.1 `ToolRegistry` 就是一个 HashMap

```rust
// codex-rs/core/src/tools/registry.rs:322
pub struct ToolRegistry {
    tools: HashMap<ToolName, Arc<dyn CoreToolRuntime>>,
}

impl ToolRegistry {
    pub(crate) fn from_tools(tools: impl IntoIterator<Item = Arc<dyn CoreToolRuntime>>) -> Self {
        let mut tools_by_name = HashMap::new();
        for tool in tools {
            let name = tool.tool_name();
            if tools_by_name.contains_key(&name) {
                error_or_panic(format!("tool {name} already registered"));
                continue;
            }
            tools_by_name.insert(name, tool);
        }
        Self::new(tools_by_name)
    }
```

`codex-rs/core/src/tools/registry.rs:322-343`

**没有全局单例注册表。** `ToolRegistry` 是 per-turn 构造的，随 `ToolRouter` 一起丢弃。

### 8.2 构建流程

入口 `built_tools()`（`codex-rs/core/src/session/turn.rs:1218`）在**每个 turn** 被调，最终落到：

```rust
// codex-rs/core/src/tools/spec_plan.rs:169
fn build_tool_specs_and_registry(
    step_context: &StepContext,
    params: ToolRouterParams<'_>,
    tool_search_handler_cache: &ToolSearchHandlerCache,
) -> (Vec<ToolSpec>, ToolRegistry) {
    // ...
    let mut planned_tools = PlannedTools::default();
    add_tool_sources(&context, &mut planned_tools);
    apply_direct_model_only_namespace_overrides(turn_context, &mut planned_tools);
    append_tool_search_executor(&context, &mut planned_tools);
    prepend_code_mode_executors(&context, &mut planned_tools);
    build_model_visible_specs_and_registry(turn_context, planned_tools)
}
```

`codex-rs/core/src/tools/spec_plan.rs:169-202`

`add_tool_sources`（`:584-620`）分七组挂载：

```rust
// codex-rs/core/src/tools/spec_plan.rs:610
    add_shell_tools(context, planned_tools);
    add_mcp_resource_tools(context, planned_tools);
    add_core_utility_tools(context, planned_tools);
    add_collaboration_tools(context, planned_tools);
    add_mcp_runtime_tools(context, planned_tools);
    add_extension_tools(context, planned_tools);
    add_dynamic_tools(context, planned_tools);
    for spec in hosted_model_tool_specs(context) {
        planned_tools.add_hosted_spec(spec);
    }
```

`codex-rs/core/src/tools/spec_plan.rs:610-619`

每个工具是否挂载，由 **Feature flag + model_info + provider capabilities + config** 联合决定。抽样：
- `Feature::TokenBudget` → `new_context_window` + `get_context_remaining`（`:728-731`）
- `Feature::CurrentTimeReminder` → `current_time`（+ 可选 `sleep`）（`:733-743`）
- `Feature::RequestPermissionsTool` → `request_permissions`（`:724-726`）
- `Feature::SpawnCsv` → agent jobs（`:354-361`）
- `turn_context.model_info.apply_patch_tool_type.is_some()` → `apply_patch`（`:761-765`）
- `model_info.experimental_supported_tools` 含 `"test_sync_tool"` → `TestSyncHandler`（`:767-774`）—— 模型元数据可以点名开工具
- `provider.capabilities().namespace_tools` → 是否允许 Namespace 形态（`namespace_tools_enabled`，`:335-337`）
- guardian reviewer 会话走一条**完全独立的极简工具集**分支（`:585-608`，只有 exec/write_stdin/view_image，直接 `return`）

**特别注意 `ToolEnvironmentMode`**：`tool_environment_mode(step_context)`（`:632-634`）根据 turn 挂了几个环境决定；多环境时几乎每个工具的 schema 都会**动态多一个 `environment_id` 参数**（如 `shell_spec.rs:75-83`）。Schema 是**运行时按上下文拼出来的**，不是静态常量。

### 8.3 收敛成模型可见的 specs

```rust
// codex-rs/core/src/tools/spec_plan.rs:233
fn build_model_visible_specs_and_registry(
    turn_context: &TurnContext,
    planned_tools: PlannedTools,
) -> (Vec<ToolSpec>, ToolRegistry) {
    let PlannedTools { runtimes, hosted_specs } = planned_tools;
    let mut specs = Vec::new();
    let mut seen_tool_names = HashSet::new();
    for runtime in &runtimes {
        let tool_name = runtime.tool_name();
        if !seen_tool_names.insert(tool_name.clone()) {
            continue;
        }
        let exposure = runtime.exposure();
        if exposure.is_direct() && !is_hidden_by_code_mode_only(turn_context, &tool_name, exposure) {
            let spec = runtime.spec();
            specs.push(spec_for_model_request(turn_context, exposure, &tool_name, spec));
        }
    }
    specs.extend(hosted_specs);

    let registry = ToolRegistry::from_tools(runtimes);
    let model_visible_specs = merge_into_namespaces(specs)
        .into_iter()
        .filter(|spec| {
            namespace_tools_enabled(turn_context) || !matches!(spec, ToolSpec::Namespace(_))
        })
        .collect();

    (model_visible_specs, registry)
}
```

`codex-rs/core/src/tools/spec_plan.rs:233-272`

`merge_into_namespaces`（`:514-559`）把同名 namespace 合并成一个，成员按名字排序（保证确定性 → prompt cache 友好），空描述填 `default_namespace_description(name)` = `"Tools in the {name} namespace."`（`responses_api.rs:58-60`）。

---

## 9. 序列化 → 发给模型

```rust
// codex-rs/tools/src/tool_spec.rs:74
/// Returns JSON values that are compatible with Function Calling in the
/// Responses API:
/// https://platform.openai.com/docs/guides/function-calling?api-mode=responses
pub fn create_tools_json_for_responses_api(
    tools: &[ToolSpec],
) -> Result<Vec<Value>, serde_json::Error> {
    let mut tools_json = Vec::new();
    for tool in tools {
        let json = serde_json::to_value(tool)?;
        tools_json.push(json);
    }
    Ok(tools_json)
}
```

`codex-rs/tools/src/tool_spec.rs:74-88` —— 就是 `serde_json::to_value`，`#[serde(tag = "type")]` 自动加上 `"type": "function"` 之类。

调用点在 client：

```rust
// codex-rs/core/src/client.rs:841
let tools = create_tools_json_for_responses_api(&prompt.tools)?;
let (instructions, tools) = if model_info.use_responses_lite {
    let mut prefix = vec![ResponseItem::AdditionalTools {
        id: None,
        role: "developer".to_string(),
        tools,
    }];
    if !prompt.base_instructions.text.is_empty() {
        prefix.push(ResponseItem::Message {
            id: None,
            role: "developer".to_string(),
            content: vec![ContentItem::InputText { text: prompt.base_instructions.text.clone() }],
            phase: None,
            internal_chat_message_metadata_passthrough: None,
        });
    }
    input.splice(0..0, prefix);
    (String::new(), None)
} else {
    (prompt.base_instructions.text.clone(), Some(tools))
};
```

`codex-rs/core/src/client.rs:841-863`

**两条路**：
- 正常：工具进 `ResponsesApiRequest.tools` 字段。
- **`use_responses_lite`**：工具**被塞进对话 input 的开头**，作为一个 `role: "developer"` 的 `AdditionalTools` item，`tools` 字段设为 `None`；system prompt 也降级成 developer message。这时 hosted 工具（web_search）也一并不发（`spec_plan.rs:293-299`："Responses Lite accepts schemas for client-executed tools, not hosted Responses tools."）。

---

## 10. `tool_search` —— BM25 驱动的渐进式披露 ★★

这是整个工具层最值得学的设计。

```rust
// codex-rs/tools/src/tool_discovery.rs:6
pub const TOOL_SEARCH_TOOL_NAME: &str = "tool_search";
pub const TOOL_SEARCH_DEFAULT_LIMIT: usize = 8;
```

`codex-rs/tools/src/tool_discovery.rs:6-7`

### 10.1 检索文本怎么造

```rust
// codex-rs/tools/src/tool_search.rs:96
fn append_function_search_text(tool: &ResponsesApiTool, parts: &mut Vec<String>) {
    push_search_part(parts, tool.name.clone());
    push_search_part(parts, tool.name.replace('_', " "));   // snake_case 拆词
    push_search_part(parts, tool.description.clone());
    append_schema_search_text(&tool.parameters, parts);      // 连 schema 一起索引
}
```

`codex-rs/tools/src/tool_search.rs:96-101`。`append_schema_search_text`（`:103-121`）递归把 schema 的 `description`、每个 property 的**名字**、`items`、`anyOf` 的子 schema 全都拍平进检索文本。

### 10.2 转成 Deferred spec 时的处理

```rust
// codex-rs/tools/src/tool_search.rs:30
    pub fn from_spec(search_text: String, spec: ToolSpec, source_info: Option<ToolSearchSourceInfo>) -> Option<Self> {
        let output = match spec {
            ToolSpec::Function(mut tool) => {
                tool.defer_loading = Some(true);
                tool.output_schema = None;
                LoadableToolSpec::Function(tool)
            }
            ToolSpec::Namespace(mut namespace) => {
                if namespace.description.trim().is_empty() {
                    namespace.description = default_namespace_description(&namespace.name);
                }
                for tool in &mut namespace.tools {
                    let ResponsesApiNamespaceTool::Function(tool) = tool;
                    tool.defer_loading = Some(true);
                    tool.output_schema = None;
                }
                LoadableToolSpec::Namespace(namespace)
            }
            ToolSpec::ToolSearch { .. } | ToolSpec::WebSearch { .. } | ToolSpec::Freeform(_) => {
                return None;   // 这三种不可被搜索
            }
        };
        // ...
    }
```

`codex-rs/tools/src/tool_search.rs:30-64`

### 10.3 BM25 索引

```rust
// codex-rs/core/src/tools/handlers/tool_search.rs:74
    pub(crate) fn new(search_infos: Vec<ToolSearchInfo>) -> Self {
        let search_source_infos = search_infos.iter()
            .filter_map(|search_info| search_info.source_info.clone())
            .collect::<Vec<_>>();
        let spec = create_tool_search_tool(&search_source_infos, TOOL_SEARCH_DEFAULT_LIMIT);
        let documents: Vec<Document<usize>> = search_infos.iter()
            .map(|search_info| search_info.entry.search_text.clone())
            .enumerate()
            .map(|(idx, search_text)| Document::new(idx, search_text))
            .collect();
        let search_engine =
            SearchEngineBuilder::<usize>::with_documents(Language::English, documents).build();
        Self { search_infos, spec, search_engine }
    }
```

`codex-rs/core/src/tools/handlers/tool_search.rs:74-94` —— 用 `bm25` crate，`Language::English`，**纯本地词法检索，不用 embedding**。

索引重建有缓存：`ToolSearchHandlerCache`（`:31-66`），按 `search_infos` 的相等性判断是否复用（`Arc::ptr_eq` 可验证），避免每 turn 重建 BM25 索引。

### 10.4 `tool_search` 自己的 description 是动态生成的

```rust
// codex-rs/core/src/tools/handlers/tool_search_spec.rs:49
    let description = format!(
        "# Tool discovery\n\nSearches over deferred tool metadata with BM25 and exposes matching tools for the next model call.\n\nYou have access to tools from the following sources:\n{source_descriptions}\nSome of the tools may not have been provided to you upfront, and you should use this tool (`{TOOL_SEARCH_TOOL_NAME}`) to search for the required tools. For MCP tool discovery, always use `{TOOL_SEARCH_TOOL_NAME}` instead of `list_mcp_resources` or `list_mcp_resource_templates`."
    );
```

`codex-rs/core/src/tools/handlers/tool_search_spec.rs:49-51` —— **把当前会话可用的 MCP source 列表（名字 + 描述）现场拼进 description**，模型知道"有哪些抽屉可以翻"，但不用先看到抽屉里所有东西。

### 10.5 开关

```rust
// codex-rs/core/src/tools/spec_plan.rs:324
pub(crate) fn search_tool_enabled(turn_context: &TurnContext) -> bool {
    turn_context.model_info.supports_search_tool && namespace_tools_enabled(turn_context)
}
```

`codex-rs/core/src/tools/spec_plan.rs:324-326`。`models.json` 里所有当前模型 `supports_search_tool = true`。

`append_tool_search_executor`（`:959-981`）只在**至少有一个 Deferred 工具**时才挂 `tool_search`。

---

## 11. MCP 工具如何接入 ★

### 11.1 关键决策：开了 tool_search，MCP 工具全部变 Deferred

```rust
// codex-rs/core/src/mcp_tool_exposure.rs:19
pub(crate) fn build_mcp_tool_exposure(
    all_mcp_tools: &[McpToolInfo],
    connectors: Option<&[connectors::AppInfo]>,
    config: &Config,
    search_tool_enabled: bool,
) -> McpToolExposure {
    let mut deferred_tools = filter_non_codex_apps_mcp_tools_only(all_mcp_tools);
    if let Some(connectors) = connectors {
        deferred_tools.extend(filter_codex_apps_mcp_tools(all_mcp_tools, connectors, config));
    }

    if !search_tool_enabled {
        return McpToolExposure {
            direct_tools: deferred_tools,
            deferred_tools: None,
        };
    }

    McpToolExposure {
        direct_tools: Vec::new(),
        deferred_tools: (!deferred_tools.is_empty()).then_some(deferred_tools),
    }
}
```

`codex-rs/core/src/mcp_tool_exposure.rs:19-45`

**开了 `tool_search` → `direct_tools` 直接清空，MCP 工具一个都不进初始上下文。** 这是对"装了 10 个 MCP server 就把上下文撑爆"的正面解法。

### 11.2 `ToolInfo` —— MCP 工具的元数据载体

```rust
// codex-rs/codex-mcp/src/tools.rs:27
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ToolInfo {
    /// Raw MCP server name used for routing the tool call.
    pub server_name: String,
    /// Whether calls routed to this server may run in parallel.
    #[serde(default)]
    pub supports_parallel_tool_calls: bool,
    /// MCP server origin used for telemetry and diagnostics, when known.
    #[serde(default)]
    pub server_origin: Option<String>,
    /// Model-visible tool name used in Responses API tool declarations.
    #[serde(rename = "tool_name", alias = "callable_name")]
    pub callable_name: String,
    /// Model-visible namespace used for deferred tool loading.
    #[serde(rename = "tool_namespace", alias = "callable_namespace")]
    pub callable_namespace: String,
    /// Model-visible namespace description.
    #[serde(default, alias = "connector_description")]
    pub namespace_description: Option<String>,
    /// Raw MCP tool definition; `tool.name` is sent back to the MCP server.
    pub tool: Tool,
    #[serde(default, skip_serializing_if = "HashMap::is_empty")]
    pub openai_file_input_optional_fields: HashMap<String, Vec<String>>,
    pub connector_id: Option<String>,
    pub connector_name: Option<String>,
    #[serde(default)]
    pub plugin_display_names: Vec<String>,
}

impl ToolInfo {
    pub fn canonical_tool_name(&self) -> ToolName {
        ToolName::namespaced(self.callable_namespace.clone(), self.callable_name.clone())
    }
}
```

`codex-rs/codex-mcp/src/tools.rs:27-64`

**核心不变量**（模块 doc comment，`tools.rs:1-6`）："Raw MCP tool identities must be preserved for protocol calls, while model-visible tool names must be sanitized, deduplicated, and kept within API limits."
→ `tool.name` 是回传给 MCP server 的**原名**；`callable_namespace`/`callable_name` 是给模型看的**规范化名**。两套名字并存。

### 11.3 名字规范化：64 字节上限 + SHA1 抗碰撞

```rust
// codex-rs/codex-mcp/src/tools.rs:227
const MCP_TOOL_NAME_DELIMITER: &str = "__";
const MAX_TOOL_NAME_LENGTH: usize = 64;
const CALLABLE_NAME_HASH_LEN: usize = 12;
```

`codex-rs/codex-mcp/src/tools.rs:227-229`（另有 `LEGACY_MCP_TOOL_NAME_PREFIX = "mcp__"`，`:25`）

`normalize_tools_for_model_with_prefix`（`:116-216`）的流程：
1. 用 `server_name\0callable_namespace\0connector_id` 造 `raw_namespace_identity`，加 `callable_name\0tool.name` 造 `raw_tool_identity`；重复的直接 `warn!("skipping duplicated tool ...")` 丢掉（`:136-139`）
2. `sanitize_responses_api_tool_name` 清洗字符
3. **namespace 碰撞检测**：同一个规范化 namespace 对应多个 raw identity → 加 SHA1 后缀（`append_namespace_hash_suffix`，`:254-265`）
4. **tool 名碰撞检测**：同上，加 SHA1 后缀（`append_hash_suffix`，`:250-252`）
5. `unique_callable_parts`（`:291-318`）—— 最后兜底：若 `namespace + name` 超 64 字节或已被占用，用 `fit_callable_parts_with_hash`（`:271-289`）截断 + 12 位 SHA1 后缀，循环 `attempt` 直到唯一

```rust
// codex-rs/codex-mcp/src/tools.rs:245
fn callable_name_hash_suffix(raw_identity: &str) -> String {
    let hash = sha1_hex(raw_identity);
    format!("_{}", &hash[..CALLABLE_NAME_HASH_LEN])
}
```

### 11.4 每个 MCP 工具被包成一个 Namespace

```rust
// codex-rs/core/src/tools/handlers/mcp.rs:233
fn create_tool_spec(tool_info: &ToolInfo) -> Result<ToolSpec, serde_json::Error> {
    let tool_name = tool_info.canonical_tool_name();
    let tool = mcp_tool_to_responses_api_tool(&tool_name, &tool_info.tool)?;
    let description = tool_info.namespace_description.as_deref()
        .map(str::trim).filter(|d| !d.is_empty()).map(str::to_string)
        .or_else(|| {
            tool_info.connector_name.as_deref()
                .map(str::trim).filter(|c| !c.is_empty())
                .map(|connector_name| format!("Tools for working with {connector_name}."))
        })
        .unwrap_or_default();

    Ok(ToolSpec::Namespace(ResponsesApiNamespace {
        name: tool_info.callable_namespace.clone(),
        description,
        tools: vec![ResponsesApiNamespaceTool::Function(tool)],
    }))
}
```

`codex-rs/core/src/tools/handlers/mcp.rs:233-257` —— 每个工具先做成**单元素 namespace**，然后靠 `merge_into_namespaces`（`spec_plan.rs:515`）把同 server 的合并。

### 11.5 MCP schema 的补丁

```rust
// codex-rs/tools/src/mcp_tool.rs:6
pub fn parse_mcp_tool(tool: &rmcp::model::Tool) -> Result<ToolDefinition, serde_json::Error> {
    let mut serialized_input_schema = serde_json::Value::Object(tool.input_schema.as_ref().clone());

    // OpenAI models mandate the "properties" field in the schema. Some MCP
    // servers omit it (or set it to null), so we insert an empty object to
    // match the behavior of the Agents SDK.
    if let serde_json::Value::Object(obj) = &mut serialized_input_schema
        && obj.get("properties").is_none_or(serde_json::Value::is_null)
    {
        obj.insert("properties".to_string(), serde_json::Value::Object(serde_json::Map::new()));
    }

    let input_schema = parse_tool_input_schema(&serialized_input_schema)?;
    // ...
    Ok(ToolDefinition {
        name: tool.name.to_string(),
        description: tool.description.clone().map(Into::into).unwrap_or_default(),
        input_schema,
        output_schema: Some(mcp_call_tool_result_output_schema(structured_content_schema)),
        defer_loading: false,
    })
}
```

`codex-rs/tools/src/mcp_tool.rs:6-37`。`mcp_call_tool_result_output_schema`（`:39-60`）把 MCP 的 `outputSchema` 包进标准 `CallToolResult` 外壳（`content` / `structuredContent` / `isError` / `_meta`）。

schema 转换失败不会让整个 turn 挂掉，只是跳过这个工具：

```rust
// codex-rs/core/src/tools/spec_plan.rs:883
        for tool in mcp_tools {
            match McpHandler::new(tool.clone()) {
                Ok(handler) => planned_tools.add(handler),
                Err(err) => warn!(
                    "Skipping MCP tool `{}`: failed to build tool spec: {err}",
                    tool.canonical_tool_name()
                ),
            }
        }
```

`codex-rs/core/src/tools/spec_plan.rs:883-891`

### 11.6 并行调用判定

```rust
// codex-rs/core/src/tools/handlers/mcp.rs:76
    fn supports_parallel_tool_calls(&self) -> bool {
        // Correctly implemented MCP servers should tolerate parallel calls to
        // tools that advertise themselves as read-only.
        self.tool_info.supports_parallel_tool_calls
            || self.tool_info.tool.annotations.as_ref()
                .and_then(|annotations| annotations.read_only_hint)
                .unwrap_or(false)
    }
```

`codex-rs/core/src/tools/handlers/mcp.rs:76-87` —— server 层 opt-in（config）**或** MCP 标准的 `readOnlyHint` annotation。

### 11.7 工具过滤 & 配置

```rust
// codex-rs/codex-mcp/src/tools.rs:66
/// A tool is allowed to be used if both are true:
/// 1. enabled is None (no allowlist is set) or the tool is explicitly enabled.
/// 2. The tool is not explicitly disabled.
#[derive(Default, Clone)]
pub(crate) struct ToolFilter {
    pub(crate) enabled: Option<HashSet<String>>,
    pub(crate) disabled: HashSet<String>,
}
```

`codex-rs/codex-mcp/src/tools.rs:66-73`，`allows()` 在 `:90-98`。

`McpServerConfig`（`codex-rs/config/src/mcp_types.rs:157`）字段：`transport`(flatten) / `auth` / `environment_id` / `enabled` / `required` / `supports_parallel_tool_calls` / `startup_timeout_sec` / `tool_timeout_sec` / `enabled_tools` / `disabled_tools` / ...

### 11.8 MCP 输出

```rust
// codex-rs/core/src/tools/context.rs:117
impl McpToolOutput {
    fn response_payload(&self) -> FunctionCallOutputPayload {
        let mut payload = self.result.as_function_call_output_payload();
        if let Some(items) = payload.content_items_mut() {
            sanitize_original_image_detail(self.original_image_detail_supported, items);
        }

        let wall_time_seconds = self.wall_time.as_secs_f64();
        let header = format!("Wall time: {wall_time_seconds:.4} seconds\nOutput:");
        // ... 前置 header ...

        // This is the context-injection form, so keep it aligned with the
        // function-call output truncation that conversation history already
        // applies. Code-mode consumers still get the raw `CallToolResult`.
        //
        // The text is serialized again inside the Responses payload, so allow
        // a small buffer for JSON escaping and wrapper overhead.
        truncate_function_output_payload(&payload, self.truncation_policy * 1.2)
    }
}
```

`codex-rs/core/src/tools/context.rs:117-147`

---

## 12. 工具返回值：一个输出，四张脸 ★

```rust
// codex-rs/tools/src/tool_output.rs:15
/// Model-facing output contract returned by executable tool runtimes.
pub trait ToolOutput: Send {
    fn log_preview(&self) -> String;
    fn success_for_logging(&self) -> bool;
    /// Whether this output contains external context that should disable memory generation when
    /// `memories.disable_on_external_context` is enabled.
    fn contains_external_context(&self) -> bool { false }
    fn to_response_item(&self, call_id: &str, payload: &ToolPayload) -> ResponseInputItem;
    fn post_tool_use_id(&self, call_id: &str) -> String { call_id.to_string() }
    fn post_tool_use_input(&self, _payload: &ToolPayload) -> Option<JsonValue> { None }
    fn post_tool_use_response(&self, _call_id: &str, _payload: &ToolPayload) -> Option<JsonValue> { None }
    fn code_mode_result(&self, payload: &ToolPayload) -> JsonValue {
        response_input_to_code_mode_result(self.to_response_item("", payload))
    }
}
```

`codex-rs/tools/src/tool_output.rs:15-53`

四个消费方：
1. **模型** ← `to_response_item()`
2. **日志/遥测** ← `log_preview()` + `success_for_logging()`
3. **Hook** ← `post_tool_use_id/input/response()`
4. **Code Mode（JS 沙箱）** ← `code_mode_result()`

`ExecCommandToolOutput` 完美演示了 1 和 4 的分裂：

```rust
// codex-rs/core/src/tools/context.rs:443 —— 模型看到的是纯文本
    fn response_text(&self) -> String {
        let mut sections = Vec::new();
        if !self.chunk_id.is_empty() {
            sections.push(format!("Chunk ID: {}", self.chunk_id));
        }
        let wall_time_seconds = self.wall_time.as_secs_f64();
        sections.push(format!("Wall time: {wall_time_seconds:.4} seconds"));
        if let Some(exit_code) = self.exit_code {
            sections.push(format!("Process exited with code {exit_code}"));
        }
        if let Some(process_id) = &self.process_id {
            sections.push(format!("Process running with session ID {process_id}"));
        }
        if let Some(original_token_count) = self.original_token_count {
            sections.push(format!("Original token count: {original_token_count}"));
        }
        sections.push("Output:".to_string());
        sections.push(self.truncated_output(self.model_output_max_tokens()));
        sections.join("\n")
    }
```

`codex-rs/core/src/tools/context.rs:443-469`

```rust
// codex-rs/core/src/tools/context.rs:375 —— code-mode 看到的是结构化 JSON
    fn code_mode_result(&self, _payload: &ToolPayload) -> JsonValue {
        #[derive(Serialize)]
        struct UnifiedExecCodeModeResult {
            #[serde(skip_serializing_if = "Option::is_none")]
            chunk_id: Option<String>,
            wall_time_seconds: f64,
            #[serde(skip_serializing_if = "Option::is_none")]
            exit_code: Option<i32>,
            #[serde(skip_serializing_if = "Option::is_none")]
            session_id: Option<i32>,
            #[serde(skip_serializing_if = "Option::is_none")]
            original_token_count: Option<usize>,
            output: String,
        }
        // ...
    }
```

`codex-rs/core/src/tools/context.rs:375-405` —— 这正好对应 `unified_exec_output_schema()`（`shell_spec.rs:261-293`）声明的 schema。**同一个工具，直接调用返回文本，在 JS 里调用返回对象。**

---

## 13. 裁剪（truncation）—— 三层防线 ★

### 策略类型

```rust
// codex-rs/protocol/src/protocol.rs:3284
pub enum TruncationPolicy {
    Bytes(usize),
    Tokens(usize),
}
```

`codex-rs/protocol/src/protocol.rs:3284-3287`。`token_budget()` / `byte_budget()` 双向估算（`:3298-3317`），还实现了 `Mul<f64>`（`:3319-3332`）。

**默认值**：Rust 侧 fallback 是 `TruncationPolicyConfig::bytes(10_000)`（`codex-rs/protocol/src/openai_models.rs:701`）；但 `models-manager/models.json` 里**每个模型都覆盖成** `{"mode": "tokens", "limit": 10000}`（如 `models.json:15-18`）。所以实际生效的是 **10000 tokens**。

### 第一层：工具自己裁

```rust
// codex-rs/core/src/tools/context.rs:409
    fn model_output_max_tokens(&self) -> usize {
        resolve_max_tokens(self.max_output_tokens).min(self.truncation_policy.token_budget())
    }
```

`codex-rs/core/src/tools/context.rs:409-411` —— **模型可以在参数里请求 `max_output_tokens`，但会被模型的 truncation_policy 上限 clamp 住**（description 里也明说了："larger requests may be capped by policy."，`shell_spec.rs:54`）。

### 第二层：历史容器裁（关键）

```rust
// codex-rs/core/src/context_manager/history.rs:370
    fn process_item(&self, item: &ResponseItem, policy: TruncationPolicy) -> ResponseItem {
        let policy_with_serialization_budget = policy * 1.2;
        match item {
            ResponseItem::FunctionCallOutput { id, call_id, output, .. } => ResponseItem::FunctionCallOutput {
                // ...
                output: truncate_function_output_payload(output, policy_with_serialization_budget),
                // ...
            },
            // CustomToolCallOutput 同理
```

`codex-rs/core/src/context_manager/history.rs:370-396`

**`policy * 1.2`** —— 给 JSON 转义/包装开销留 20% 余量。这个 1.2 在 MCP 输出那边也一模一样（`context.rs:146`）。

```rust
// codex-rs/core/src/context_manager/history.rs:463
pub(crate) fn truncate_function_output_payload(
    output: &FunctionCallOutputPayload,
    policy: TruncationPolicy,
) -> FunctionCallOutputPayload {
    let body = match &output.body {
        FunctionCallOutputBody::Text(content) => {
            FunctionCallOutputBody::Text(truncate_text(content, policy))
        }
        FunctionCallOutputBody::ContentItems(items) => FunctionCallOutputBody::ContentItems(
            truncate_function_output_items_with_policy(items, policy),
        ),
    };
    FunctionCallOutputPayload { body, success: output.success }
}
```

`codex-rs/core/src/context_manager/history.rs:463-480`

### 裁剪算法本体

```rust
// codex-rs/utils/output-truncation/src/lib.rs:12
pub fn formatted_truncate_text(content: &str, policy: TruncationPolicy) -> String {
    if content.len() <= policy.byte_budget() {
        return content.to_string();
    }
    let original_token_count = approx_token_count(content);
    let total_lines = content.lines().count();
    let result = truncate_text(content, policy);
    format!(
        "Warning: truncated output (original token count: {original_token_count})\nTotal output lines: {total_lines}\n\n{result}"
    )
}

pub fn truncate_text(content: &str, policy: TruncationPolicy) -> String {
    match policy {
        TruncationPolicy::Bytes(bytes) => truncate_middle_chars(content, bytes),
        TruncationPolicy::Tokens(tokens) => truncate_middle_with_token_budget(content, tokens).0,
    }
}
```

`codex-rs/utils/output-truncation/src/lib.rs:12-30`

**中间截断（truncate_middle）**，保头保尾 —— 对编译错误/测试输出这类"开头是命令、结尾是结论"的文本最友好。并且把 `original token count` 和 `total lines` 告诉模型，让它知道自己丢了多少。

多 content item 的情况（`truncate_function_output_items_with_policy`，`lib.rs:83-145`）：
- 按预算**逐个消费** text item
- **image / encrypted item 不占预算，全部保留**（`:124-134`）
- 预算耗尽后的 text item 统计成 `"[omitted {n} text items ...]"`（`:138-142`）

### 第三层：遥测预览裁

```rust
// codex-rs/tools/src/tool_output.rs:11
const TELEMETRY_PREVIEW_MAX_BYTES: usize = 2 * 1024;
const TELEMETRY_PREVIEW_MAX_LINES: usize = 64;
const TELEMETRY_PREVIEW_TRUNCATION_NOTICE: &str = "[... telemetry preview truncated ...]";
```

`codex-rs/tools/src/tool_output.rs:11-13`（同样的常量在 `core/src/tools/mod.rs:32-35` 又定义了一份）。日志预览 2 KiB / 64 行封顶 —— 日志预算和模型预算**故意脱钩**。

---

## 14. Code Mode —— 第二套"工具调用协议"

```rust
// codex-rs/protocol/src/openai_models.rs:305
pub enum ToolMode {
    Direct,
    CodeMode,
    CodeModeOnly,
}
```

`codex-rs/protocol/src/openai_models.rs:305-309`

```rust
// codex-rs/core/src/tools/mod.rs:64
fn effective_tool_mode(turn_context: &TurnContext) -> ToolMode {
    if crate::guardian::is_guardian_reviewer_source(&turn_context.session_source) {
        return ToolMode::Direct;
    }
    turn_context.model_info.tool_mode.unwrap_or_else(|| {
        if turn_context.config.features.enabled(Feature::CodeModeOnly) {
            ToolMode::CodeModeOnly
        } else if turn_context.config.features.enabled(Feature::CodeMode) {
            ToolMode::CodeMode
        } else {
            ToolMode::Direct
        }
    })
}
```

`codex-rs/core/src/tools/mod.rs:64-78`

**`models-manager/models.json` 里 `gpt-5.6-sol` / `gpt-5.6-terra` / `gpt-5.6-luna` 三个模型的 `tool_mode` 都是 `"code_mode_only"`**（`models.json:20/133/244`）。也就是说**最新一代模型的默认工具调用方式已经不是 JSON function call，而是写 JavaScript**。

```rust
// codex-rs/code-mode-protocol/src/lib.rs:45
pub const PUBLIC_TOOL_NAME: &str = "exec";
```

`exec` 的 description（`code-mode-protocol/src/description.rs:12-35`，`EXEC_DESCRIPTION_TEMPLATE`）节选：

```
Run JavaScript code to orchestrate/compose tool calls
- Evaluates the provided JavaScript code in a fresh V8 isolate as an async module.
- All nested tools are available on the global `tools` object, for example `await tools.exec_command(...)`. Tool names are exposed as normalized JavaScript identifiers, for example `await tools.mcp__ologs__get_profile(...)`.
- Runs raw JavaScript -- no Node, no file system, no network access, no console.
- You may optionally start the tool input with a first-line pragma like `// @exec: {"yield_time_ms": 10000, "max_output_tokens": 1000}`.
...
- `ALL_TOOLS`: metadata for the enabled nested tools as `{ name, description }` entries.
- `yield_control()`: yields the accumulated output to the model immediately while the script keeps running.
```

### `output_schema` 的唯一用途：渲染 TypeScript 签名

```rust
// codex-rs/code-mode-protocol/src/description.rs:388
fn render_code_mode_sample_for_definition(definition: &ToolDefinition) -> String {
    let input_name = match definition.kind {
        CodeModeToolKind::Function => "args",
        CodeModeToolKind::Freeform => "input",
    };
    let input_type = match definition.kind {
        CodeModeToolKind::Function => definition.input_schema.as_ref()
            .map(render_json_schema_to_typescript)
            .unwrap_or_else(|| "unknown".to_string()),
        CodeModeToolKind::Freeform => "string".to_string(),
    };
    let output_type = if let Some(structured_content_schema) =
        mcp_structured_content_schema(definition.output_schema.as_ref())
    {
        let structured_content_type = render_json_schema_to_typescript(structured_content_schema);
        if structured_content_type == "unknown" {
            "CallToolResult".to_string()
        } else {
            format!("CallToolResult<{structured_content_type}>")
        }
    } else {
        definition.output_schema.as_ref()
            .map(render_json_schema_to_typescript)
            .unwrap_or_else(|| "unknown".to_string())
    };
    render_code_mode_sample(&definition.description, &definition.name, input_name, input_type, output_type)
}
```

`codex-rs/code-mode-protocol/src/description.rs:388-424`

→ 产出形如 `mcp__foo__bar(args: { x: string }): Promise<CallToolResult<{ y: number }>>;` 的 TS 声明，塞进 `exec` 工具的 description。所以 **JSON Schema 是给 Direct 模式的，TypeScript 是给 Code Mode 的，源头是同一份 `JsonSchema` struct**。

还有一段 `MCP_TYPESCRIPT_PREAMBLE`（`description.rs:45-120`）—— 完整的 MCP `CallToolResult` TypeScript 类型定义，只在 `code_mode_only` 且存在 MCP 工具时才注入（`build_exec_tool_description`，`:266-274`）。

`is_code_mode_nested_tool`（`:247-249`）：除了 `exec` 和 `wait` 自己，所有工具都能作为嵌套工具。
`is_hidden_by_code_mode_only`（`spec_plan.rs:430-441`）：CodeModeOnly 时把嵌套工具从模型可见 spec 列表里摘掉——模型只看到 `exec` 和 `wait` 两个工具。

---

## 15. Description / Prompt 的写法讲究

从源码里能提炼出这些一贯的写法：

1. **默认值写进 description，不写进 schema**（JSON Schema 没有 `default` 字段被使用）：
   `"Wait before yielding output. Defaults to 10000 ms; effective range is 250-30000 ms."`（`shell_spec.rs:48`）
   `"Output token budget. Defaults to 10000 tokens; larger requests may be capped by policy."`（`shell_spec.rs:54`）

2. **行为约束写 description**（schema 表达不了的）：
   `"At most one step can be in_progress at a time."`（`plan_spec.rs:46`）

3. **反引号引用参数名 / 工具名**：
   `"Always set the `workdir` param when using the shell_command function. Do not use `cd` unless absolutely necessary."`（`shell_spec.rs:205-206`）

4. **平台条件编译不同 description**：
   ```rust
   // codex-rs/core/src/tools/handlers/shell_spec.rs:90
           description: if cfg!(windows) {
               format!(
                   "Runs a command in a PTY, returning output or a session ID for ongoing interaction.\n\n{}",
                   windows_shell_guidance()
               )
           } else {
               "Runs a command in a PTY, returning output or a session ID for ongoing interaction."
                   .to_string()
           },
   ```
   Windows 版还塞了一整段安全规则（`windows_shell_guidance()`，`shell_spec.rs:402-407`：不要跨 shell 组合破坏性命令、递归删除前先验证绝对路径、`Start-Process` 加 `-WindowStyle Hidden`）。**description 被当作 prompt 的一部分来承载安全约束。**

5. **schema 随 feature 动态变形，description 也跟着变**：
   ```rust
   // codex-rs/core/src/tools/handlers/shell_spec.rs:303
       let sandbox_permissions_description = if exec_permission_approvals_enabled {
           "Per-command sandbox override. Defaults to `use_default`; use `with_additional_permissions` with `additional_permissions`, or `require_escalated` for unsandboxed execution."
       } else {
           "Per-command sandbox override. Defaults to `use_default`; use `require_escalated` for unsandboxed execution."
       };
   ```
   enum 的取值列表也同步增删（`shell_spec.rs:298-302`）。

6. **Freeform 工具明确告诉模型"别包 JSON"**：
   ```rust
   // codex-rs/core/src/tools/handlers/apply_patch_spec.rs:18
       ToolSpec::Freeform(FreeformTool {
           name: "apply_patch".to_string(),
           description: "Use the `apply_patch` tool to edit files. This is a FREEFORM tool, so do not wrap the patch in JSON.".to_string(),
           format: FreeformToolFormat {
               r#type: "grammar".to_string(),
               syntax: "lark".to_string(),
               definition,
           },
       })
   ```
   `codex-rs/core/src/tools/handlers/apply_patch_spec.rs:18-26`。**lark 文法**从 `apply_patch.lark` `include_str!` 进来（`:5`），多环境时还会在运行时给文法**打补丁**加一条 `environment_id` 规则（`:11-14`，字符串替换 `start:` 那一行）。

7. **动态拼装 description**：`tool_search` 把可用 source 列表拼进去（`tool_search_spec.rs:24-51`）；`spawn_agent` 把可用 model / agent type 拼进去（`spec_plan.rs:417-428` + `multi_agents_spec.rs`）。

8. **Namespace description 会被前置到成员工具**（code-mode 渲染时）：
   ```rust
   // codex-rs/tools/src/code_mode.rs:69
               if let ToolSpec::Namespace(namespace) = spec {
                   let namespace_description = namespace.description.trim();
                   if !namespace_description.is_empty() {
                       for definition in &mut definitions {
                           definition.description =
                               format!("{namespace_description}\n\n{}", definition.description);
                       }
                   }
               }
   ```
   `codex-rs/tools/src/code_mode.rs:68-77`

---

## 16. 调用链：从模型输出到工具执行

```rust
// codex-rs/core/src/tools/router.rs:113
    pub fn build_tool_call(item: ResponseItem) -> Result<Option<ToolCall>, FunctionCallError> {
        match item {
            ResponseItem::FunctionCall { name, namespace, arguments, call_id, .. } => {
                let tool_name = ToolName::new(namespace, name);
                Ok(Some(ToolCall { tool_name, call_id, payload: ToolPayload::Function { arguments } }))
            }
            ResponseItem::ToolSearchCall { call_id: Some(call_id), execution, arguments, .. }
                if execution == "client" => { /* → ToolPayload::ToolSearch */ }
            ResponseItem::ToolSearchCall { .. } => Ok(None),
            ResponseItem::CustomToolCall { name, namespace, input, call_id, .. } => Ok(Some(ToolCall {
                tool_name: ToolName::new(namespace, name),
                call_id,
                payload: ToolPayload::Custom { input },
            })),
            _ => Ok(None),
        }
    }
```

`codex-rs/core/src/tools/router.rs:112-161`

然后 `ToolRegistry::dispatch_any_with_terminal_outcome`（`registry.rs:405-670`）跑完整生命周期：

1. `turn_state.tool_calls += 1`（`:433-439`）
2. `ToolDispatchTrace::start`（`:441`）
3. 查表；找不到 → `unsupported_tool_call_message`（`:734-739`）→ `RespondToModel` 错误（**告诉模型，不 panic**）
4. `telemetry_tags()`；`mcp_server`/`mcp_server_origin` 走 trace field，其余走 tag（`:463-474`）
5. `matches_kind(&payload)` 校验 → 不匹配是 `Fatal`（`:475-491`）
6. `notify_tool_start`（`:493`）
7. **PreToolUse hooks**（`:495-539`）：可以 `Blocked(message)`，也可以返回 `updated_input` **改写工具参数**（`with_updated_hook_input`）
8. `handle_any_tool`（`:686-711`），顺带检查 `contains_external_context()` → 污染 memory 模式
9. **PostToolUse hooks**（`:583-598`）：可以 `should_block` 拒绝结果；也可以给 `feedback_message` —— 这时用 `PostToolUseFeedbackOutput`（`:186-207`）把**模型可见输出换掉，但原始输出仍保留给日志和 code-mode**
10. `notify_tool_finish`（`:625-630`）

`FunctionCallError` 二分（`RespondToModel` vs `Fatal`）是关键：前者把错误消息喂回模型让它自己纠正，后者中止 turn。

**并行**：`supports_parallel_tool_calls()` 默认 `false`（`tool_executor.rs:64-66`）。只有极少数返回 `true` —— `tool_search`（`handlers/tool_search.rs:106`）、read-only 的 MCP 工具、extension 工具透传。判定点在 `core/src/tools/parallel.rs:100`。

---

## 17. 这个项目"没做"或"做得很轻"的事 ★

诚实列出来，这些空白本身就是设计信号：

1. **没有任何工具注册宏**。没有 `#[tool]` 属性宏，没有 `inventory`/`linkme` 编译期注册，没有 `schemars` 派生工具 schema。工具清单就是 `spec_plan.rs` 里 800 行命令式代码。**代价**：加工具要改 4 个地方（新 handler 文件、新 spec 文件、`handlers/mod.rs` 的 `pub use`、`spec_plan.rs` 的 `use` + `add_*` 分支）。**收益**：可见性/开关逻辑全部显式、可读、可 grep，没有隐式全局状态。

2. **`strict` 永远是 `false`**（`responses_api.rs:32` 的 TODO 从未兑现）。不用 OpenAI Structured Outputs 的严格函数调用；参数校验全靠 handler 里的 `parse_arguments::<T>()`（`handlers/mod.rs:84-91`）失败后返回 `RespondToModel` 让模型重试。

3. **`output_schema` 不发给模型**（`#[serde(skip)]`）。只喂 code-mode 的 TS 渲染器。Direct 模式下模型对返回值形状一无所知，只能靠 description 里的自然语言。

4. **没有工具版本 / 废弃标记 / 稳定性等级**。旧工具靠 `ToolExposure::Hidden` 苟活。

5. **没有工具级的权限元数据**。除了 MCP 的 `read_only_hint`（且只用于并行判定，不用于安全），Codex 不在工具定义里声明"这个工具会写文件/联网"。安全完全由 `orchestrator.rs` + `sandboxing.rs` + `execpolicy` 在**执行时**基于**命令内容**判断，而不是基于工具身份。

6. **没有工具调用的重试 / 幂等语义**。

7. **`ToolRegistry` 没有全局单例**，每 turn 重建 HashMap。好处是配置/feature 变更立即生效；代价是每 turn 都要重新构造几十个 `Arc<dyn CoreToolRuntime>`（BM25 索引倒是缓存了，见 `ToolSearchHandlerCache`）。

8. **`tool_search` 用 BM25 而非 embedding**。纯本地、零延迟、零依赖，但语义检索能力弱于向量检索。

---

## 18. 关键常量速查表

| 常量 | 值 | 位置 |
|---|---|---|
| `MAX_COMPACT_TOOL_SCHEMA_BYTES` | `5_000` | `tools/src/json_schema.rs:222` |
| `MAX_COMPACT_TOOL_SCHEMA_DEPTH` | `3` | `tools/src/json_schema.rs:223` |
| `TOOL_SEARCH_DEFAULT_LIMIT` | `8` | `tools/src/tool_discovery.rs:7` |
| `TOOL_SEARCH_TOOL_NAME` | `"tool_search"` | `tools/src/tool_discovery.rs:6` |
| `MAX_TOOL_NAME_LENGTH` | `64` | `codex-mcp/src/tools.rs:228` |
| `CALLABLE_NAME_HASH_LEN` | `12`（SHA1 前 12 位十六进制） | `codex-mcp/src/tools.rs:229` |
| `MCP_TOOL_NAME_DELIMITER` | `"__"` | `codex-mcp/src/tools.rs:227` |
| `LEGACY_MCP_TOOL_NAME_PREFIX` | `"mcp__"` | `codex-mcp/src/tools.rs:25` |
| `TELEMETRY_PREVIEW_MAX_BYTES` | `2 * 1024` | `tools/src/tool_output.rs:11` |
| `TELEMETRY_PREVIEW_MAX_LINES` | `64` | `tools/src/tool_output.rs:12` |
| 默认 truncation policy | `Tokens(10000)`（models.json）/ `Bytes(10_000)`（Rust fallback） | `models-manager/models.json:15-18` / `protocol/src/openai_models.rs:701` |
| 历史裁剪 serialization buffer | `policy * 1.2` | `core/src/context_manager/history.rs:371` |
| `PUBLIC_TOOL_NAME`（code mode） | `"exec"` | `code-mode-protocol/src/lib.rs:45` |
| `MAX_JS_SAFE_INTEGER` | `(1 << 53) - 1` | `code-mode-protocol/src/description.rs:9` |

---

## 19. 想改工具层，从哪儿下手

| 目的 | 文件 |
|---|---|
| 看"这个 turn 模型到底能看到哪些工具" | `core/src/tools/spec_plan.rs:159` `build_tool_router()` → `:584` `add_tool_sources()` |
| 加一个新内置工具 | 新建 `handlers/xxx_spec.rs` + `handlers/xxx.rs`，在 `handlers/mod.rs` 导出，在 `spec_plan.rs` 的 `add_*` 里挂上 |
| 改 schema 表达能力 | `tools/src/json_schema.rs:41` |
| 改发给模型的 JSON 形状 | `tools/src/tool_spec.rs:17` + `tools/src/responses_api.rs:26` |
| 改 MCP 名字/命名空间策略 | `codex-mcp/src/tools.rs:116` |
| 改 MCP 直连 vs 延迟策略 | `core/src/mcp_tool_exposure.rs:19` |
| 改工具输出裁剪 | `utils/output-truncation/src/lib.rs` + `core/src/context_manager/history.rs:463` |
| 改工具执行生命周期/hook | `core/src/tools/registry.rs:405` |
| 改 code-mode 的 TS 渲染 | `code-mode-protocol/src/description.rs:388` |
