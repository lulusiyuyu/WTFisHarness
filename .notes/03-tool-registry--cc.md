# 03 · Tool Registry（工具注册表）— ClaudeCode 源码解剖

> 目标仓库：`/home/lsy/project_set/playground/WTFisHarness/claudecode-src`
> 所有行号基于当前 checkout，路径相对 `claudecode-src/`。
> 一句话结论：**ClaudeCode 没有"注册表"这个运行时对象。工具注册就是 `tools.ts` 里一个手写的数组字面量 `getAllBaseTools()`；真正的复杂度全部堆在「一个 Tool 对象要实现 50 多个字段」的巨型接口、以及「Zod → JSON Schema → 会话级冻结缓存 → defer_loading」这条序列化流水线上。**

---

## 1. 总体架构：三个文件，一条流水线

```
src/Tool.ts        ← 工具契约（Tool 类型 ~50 字段）+ buildTool() 默认值注入
src/tools.ts       ← "注册表"：一个数组字面量 + 三层门控 + 去重排序
src/utils/api.ts   ← toolToAPISchema()：Tool 对象 → Anthropic BetaTool wire 格式
```

数据流（单次 API 请求）：

```
getAllBaseTools()            tools.ts:193      硬编码数组，编译期/env 门控
  → getTools(permCtx)        tools.ts:271      deny 规则过滤 + isEnabled() 过滤
  → assembleToolPool()       tools.ts:345      + MCP 工具，分区排序，uniqBy 去重
  → claude.ts:1231           filteredTools.map(toolToAPISchema)
      → toolToAPISchema()    api.ts:119
          ├─ toolSchemaCache  api.ts:151       会话级冻结（防 prompt cache 抖动）
          ├─ zodToJsonSchema  api.ts:160       Zod v4 → JSON Schema（WeakMap 缓存）
          ├─ tool.prompt()    api.ts:171       ← 这才是发给模型的 description！
          └─ defer_loading    api.ts:224       tool search
  → messages.create({ tools: [...] })
```

**关键认知**：所谓 registry 只是一个 `return [...]`。没有 `registerTool()`，没有装饰器，没有 DI 容器，没有插件式动态注册（MCP 例外，见 §9）。想加工具就改 `tools.ts` 的数组。

---

## 2. Tool 契约：一个接口，50+ 个字段

`src/Tool.ts:362-695` 定义 `Tool<Input, Output, P>`。这是整份代码里信息密度最高的类型。按职责分组：

### 2.1 身份 / 元数据
| 字段 | 行号 | 说明 |
|---|---|---|
| `name: string` | `Tool.ts:456` | 模型看到的名字（`'Read'`、`'Bash'`、`'mcp__server__tool'`） |
| `aliases?: string[]` | `Tool.ts:371` | 重命名时的向后兼容。`findToolByName()`/`toolMatchesName()` 会一起匹配（`Tool.ts:348-360`） |
| `searchHint?: string` | `Tool.ts:378` | **3–10 词的能力短语，专供 ToolSearch 关键词匹配**。注释明确要求"不要重复工具名里已有的词（如 NotebookEdit 用 'jupyter'）" |
| `isMcp?` / `isLsp?` | `Tool.ts:436-437` | 来源标记 |
| `mcpInfo?: {serverName, toolName}` | `Tool.ts:455` | MCP 原始（未规范化）名字，权限检查用 |

实际 aliases 只有 4 处：`AgentTool.tsx:228`（`Task` ← 旧名）、`TaskStopTool.ts:44`（`KillShell`）、`TaskOutputTool.tsx:150`（`AgentOutputTool`, `BashOutputTool`）、`BriefTool.ts:138`。

### 2.2 模型接口（schema + 文案）
```ts
// src/Tool.ts:386-400
  description(
    input: z.infer<Input>,
    options: { isNonInteractiveSession: boolean; toolPermissionContext: ToolPermissionContext; tools: Tools },
  ): Promise<string>
  readonly inputSchema: Input                       // zod
  readonly inputJSONSchema?: ToolInputJSONSchema    // 逃生口：直接给 JSON Schema
  outputSchema?: z.ZodType<unknown>
```
```ts
// src/Tool.ts:518-523
  prompt(options: {
    getToolPermissionContext: () => Promise<ToolPermissionContext>
    tools: Tools
    agents: AgentDefinition[]
    allowedAgentTypes?: string[]
  }): Promise<string>
```

**⚠️ 最大的命名陷阱：`description()` 不是发给模型的 description，`prompt()` 才是。**

- `toolToAPISchema()` 用的是 `await tool.prompt(...)` → `api.ts:171`：
  ```ts
  base = { name: tool.name, description: await tool.prompt({...}), input_schema }
  ```
- `tool.description(input, opts)` 接收**具体的一次调用输入**，返回一句人话，只在 3 处被调用：权限对话框标题 `hooks/useCanUseTool.tsx:56`、swarm 内进程 runner `utils/swarm/inProcessRunner.ts:185`、MCP 工具详情面板 `components/mcp/MCPToolDetailView.tsx:70`。
- 对比：`GrepTool.ts:166` 的 `description()` 返回长文档（历史遗留），`GrepTool.ts:241` 才是 `prompt()`；`BashTool.tsx:427` 的 `description({description})` 直接把模型自己填的 `description` 参数回显出来当 UI 标题。

### 2.3 行为分类（驱动权限 / 并发 / 压缩 / UI 折叠）
| 字段 | 行号 | 默认 | 用途 |
|---|---|---|---|
| `isEnabled()` | 404 | `true` | 运行时开关 |
| `isReadOnly(input)` | 405 | `false` | 权限 + acceptEdits 模式 |
| `isConcurrencySafe(input)` | 402 | `false` | **并发批次分区**（§8） |
| `isDestructive?(input)` | 406 | `false` | "只在不可逆操作（删除/覆盖/发送）时设 true" |
| `isOpenWorld?(input)` | 434 | — | 外部世界交互 |
| `isSearchOrReadCommand?()` | 429 | — | 返回 `{isSearch, isRead, isList}`，UI 折叠成一行 |
| `interruptBehavior?()` | 416 | `'block'` | 用户中途发消息时：`'cancel'` 丢弃结果 / `'block'` 让新消息排队 |
| `requiresUserInteraction?()` | 435 | — | |
| `shouldDefer?` / `alwaysLoad?` | 442 / 449 | — | tool search 的正反两面（§7） |
| `strict?` | 472 | — | 开启 API strict 模式，仅在 `tengu_tool_pear` gate 打开时生效 |
| `maxResultSizeChars: number` | 466 | **必填** | 结果落盘阈值（§6） |

### 2.4 生命周期钩子
```ts
// src/Tool.ts:481-516
  backfillObservableInput?(input: Record<string, unknown>): void
  validateInput?(input, context): Promise<ValidationResult>
  checkPermissions(input, context): Promise<PermissionResult>
  getPath?(input): string
  preparePermissionMatcher?(input): Promise<(pattern: string) => boolean>
  toAutoClassifierInput(input): unknown
```
`backfillObservableInput` 的注释很有信息量（`Tool.ts:474-480`）：它只作用于 **input 的副本**，给 SDK stream / transcript / canUseTool / PreToolUse/PostToolUse hook 看；**原始 API-bound input 永不被改**，因为改了会破坏 prompt cache。必须幂等。实例见 `FileReadTool.ts:388-394`——把 `~`/相对路径展开成绝对路径，防止 hook 白名单被 `~` 绕过。

### 2.5 UI 渲染（占了接口一半篇幅）
`renderToolUseMessage` / `renderToolResultMessage` / `renderToolUseProgressMessage` / `renderToolUseErrorMessage` / `renderToolUseRejectedMessage` / `renderToolUseQueuedMessage` / `renderGroupedToolUse` / `renderToolUseTag` / `getToolUseSummary` / `getActivityDescription` / `isResultTruncated` / `isTransparentWrapper` / `extractSearchText`（`Tool.ts:539-694`）。

`extractSearchText` 的注释（`Tool.ts:581-599`）是全仓库最"工程师味"的一段：它要求返回**transcript 模式下屏幕上真正可见的文本**，因为 transcript 搜索的"计数"用这个字符串、"高亮"扫的是真实屏幕缓冲区——两者不一致就是 bug。允许 under-count，不允许 phantom。

### 2.6 数据结构
```ts
// src/Tool.ts:321-336
export type ToolResult<T> = {
  data: T
  newMessages?: (UserMessage | AssistantMessage | AttachmentMessage | SystemMessage)[]
  // contextModifier is only honored for tools that aren't concurrency safe.
  contextModifier?: (context: ToolUseContext) => ToolUseContext
  /** MCP protocol metadata (structuredContent, _meta) to pass through to SDK consumers */
  mcpMeta?: { _meta?: Record<string, unknown>; structuredContent?: Record<string, unknown> }
}
```
`ToolUseContext`（`Tool.ts:158-300`）是工具能看到的一切：`options.tools`（自己也在里面，可自省）、`abortController`、`readFileState`、`getAppState/setAppState`、~20 个可选回调（`setToolJSX`、`addNotification`、`requestPrompt`、`handleElicitation`…）。**工具通过这个 context 反向操作 UI 和会话状态**——这是它和"纯函数式 tool"最大的区别。

---

## 3. buildTool()：默认值注入 + fail-closed

```ts
// src/Tool.ts:757-792
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: (_input?: unknown) => false,
  isReadOnly: (_input?: unknown) => false,
  isDestructive: (_input?: unknown) => false,
  checkPermissions: (input, _ctx?) => Promise.resolve({ behavior: 'allow', updatedInput: input }),
  toAutoClassifierInput: (_input?: unknown) => '',
  userFacingName: (_input?: unknown) => '',
}

export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  } as BuiltTool<D>
}
```

设计要点（`Tool.ts:743-755` 注释原话）：
- **fail-closed where it matters**：`isConcurrencySafe`/`isReadOnly`/`isDestructive` 默认 `false`（假设会写、假设不安全）。
- `checkPermissions` 默认 `allow`——注意这不是"不检查"，而是"**交给通用权限系统**"（deny/ask 规则仍然跑）。工具级 `checkPermissions` 只放工具特有逻辑。
- `toAutoClassifierInput` 默认返回 `''`，意思是"跳过安全分类器"——**有安全含义的工具必须自己覆盖**。`FileReadTool.ts:379` 返回 `input.file_path`；`GrepTool.ts:188` 返回 `` `${pattern} in ${path}` ``。
- `ToolDef` 类型（`Tool.ts:721-726`）= `Omit<Tool, DefaultableToolKeys> & Partial<Pick<Tool, DefaultableToolKeys>>`，`BuiltTool<D>`（`Tool.ts:735-741`）在**类型层面模拟 `{...TOOL_DEFAULTS, ...def}` 的 spread**，保留字面量类型和参数个数。注释里自夸："类型语义由 60+ 个工具的 0-error typecheck 证明"。

---

## 4. 注册表 `src/tools.ts`（389 行）

### 4.1 三层门控（重要！源码里看到 ≠ 你装的 CLI 里有）

文件头第一行就是 `// biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered`（`tools.ts:1`）——**import 顺序是语义的一部分**，因为门控依赖 `require()` 的位置。

```ts
// src/tools.ts:16-52
const REPLTool =
  process.env.USER_TYPE === 'ant'
    ? require('./tools/REPLTool/REPLTool.js').REPLTool
    : null
const SleepTool =
  feature('PROACTIVE') || feature('KAIROS')
    ? require('./tools/SleepTool/SleepTool.js').SleepTool
    : null
const cronTools = feature('AGENT_TRIGGERS')
  ? [ require('./tools/ScheduleCronTool/CronCreateTool.js').CronCreateTool,
      require('./tools/ScheduleCronTool/CronDeleteTool.js').CronDeleteTool,
      require('./tools/ScheduleCronTool/CronListTool.js').CronListTool ]
  : []
```

1. **`feature('XXX')`**（bun 编译期宏，DCE 掉整块）：`PROACTIVE`/`KAIROS` → SleepTool；`AGENT_TRIGGERS` → Cron*；`MONITOR_TOOL` → MonitorTool；`KAIROS` → SendUserFileTool/PushNotificationTool；`OVERFLOW_TEST_TOOL`/`CONTEXT_COLLAPSE`/`TERMINAL_PANEL`/`WEB_BROWSER_TOOL`/`HISTORY_SNIP`/`UDS_INBOX`/`WORKFLOW_SCRIPTS`/`COORDINATOR_MODE` 各自对应工具。
2. **`process.env.USER_TYPE === 'ant'`**：REPLTool、SuggestBackgroundPRTool、ConfigTool、TungstenTool。
3. **运行时函数**：`isTodoV2Enabled()` → TaskCreate/Get/Update/List 四件套；`isAgentSwarmsEnabled()` → TeamCreate/TeamDelete；`isWorktreeModeEnabled()` → EnterWorktree/ExitWorktree；`isToolSearchEnabledOptimistic()` → ToolSearchTool；`hasEmbeddedSearchTools()` → **移除** Glob/Grep（ant-native 构建把 bfs/ugrep 编进 bun 二进制，shell 里的 find/grep 直接别名过去，所以专用工具是多余的，`tools.ts:198-201`）。

还有懒 `require` 打破循环依赖：`getTeamCreateTool()` / `getTeamDeleteTool()` / `getSendMessageTool()`（`tools.ts:63-71`）、`getPowerShellTool()`（`tools.ts:150-155`）。

### 4.2 三个入口函数
```ts
// src/tools.ts:190-193（注释原文）
/**
 * NOTE: This MUST stay in sync with https://console.statsig.com/.../claude_code_global_system_caching,
 * in order to cache the system prompt across users.
 */
export function getAllBaseTools(): Tools {
```
→ **工具清单是跨用户 prompt cache 的一部分，改数组会全网 cache miss。**

- `getTools(permissionContext)` `tools.ts:271`：
  - `CLAUDE_CODE_SIMPLE=1` → 只留 `[BashTool, FileReadTool, FileEditTool]`（`tools.ts:287`）
  - 剔除 `specialTools`（ListMcpResources / ReadMcpResource / StructuredOutput，这些按需加）
  - `filterToolsByDenyRules()` — deny 规则**在模型看到之前**就把工具摘掉（`tools.ts:262-269`），MCP server 级规则（`mcp__server`）会一次性抹掉整个 server 的工具
  - REPL 模式下隐藏 `REPL_ONLY_TOOLS`
  - 最后 `isEnabled()` 过滤
- `assembleToolPool(permCtx, mcpTools)` `tools.ts:345`：**唯一的内置+MCP 合并真源**。排序逻辑值得抄：
  ```ts
  // src/tools.ts:354-366（注释原文，删节）
  // Sort each partition for prompt-cache stability, keeping built-ins as a
  // contiguous prefix. The server's claude_code_system_cache_policy places a
  // global cache breakpoint after the last prefix-matched built-in tool; a flat
  // sort would interleave MCP tools into built-ins and invalidate all downstream
  // cache keys whenever an MCP tool sorts between existing built-ins. uniqBy
  // preserves insertion order, so built-ins win on name conflict.
  const byName = (a: Tool, b: Tool) => a.name.localeCompare(b.name)
  return uniqBy([...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)), 'name')
  ```
  **分区排序（内置块 → MCP 块）而不是整体排序**，就是为了让服务端的 global cache breakpoint 落在内置工具尾部。

---

## 5. Schema：Zod v4 → JSON Schema

### 5.1 声明方式：`lazySchema(() => z.strictObject({...}))`
```ts
// src/utils/lazySchema.ts
export function lazySchema<T>(factory: () => T): () => T {
  let cached: T | undefined
  return () => (cached ??= factory())
}
```
工具用 getter 暴露：
```ts
// src/tools/FileReadTool/FileReadTool.ts:227-243, 361-366
const inputSchema = lazySchema(() =>
  z.strictObject({
    file_path: z.string().describe('The absolute path to the file to read'),
    offset: semanticNumber(z.number().int().nonnegative().optional()).describe(
      'The line number to start reading from. Only provide if the file is too large to read at once',
    ),
    limit: semanticNumber(z.number().int().positive().optional()).describe(
      'The number of lines to read. Only provide if the file is too large to read at once.',
    ),
    pages: z.string().optional().describe(
      `Page range for PDF files (e.g., "1-5", "3", "10-20"). Only applicable to PDF files. Maximum ${PDF_MAX_PAGES_PER_READ} pages per request.`,
    ),
  }),
)
...
  get inputSchema(): InputSchema { return inputSchema() },
```
- **`z.strictObject`**（不是 `z.object`）：多余字段直接报 `unrecognized_keys`，模型幻觉出的参数会被打回。
- **`.describe()` 就是参数级 prompt**，逐字进 JSON Schema 的 `description`。
- `lazySchema` 的双重目的：① 把 Zod 构造从 module-init 推迟到首次访问（启动性能）；② **保证整个 session 内是同一个对象引用**，让 `zodToJsonSchema` 的 WeakMap 缓存能命中。

### 5.2 转换：`zodToJsonSchema`（WeakMap by identity）
```ts
// src/utils/zodToJsonSchema.ts:1-23
import { toJSONSchema, type ZodTypeAny } from 'zod/v4'
// toolToAPISchema() runs this for every tool on every API request (~60-250
// times/turn). Tool schemas are wrapped with lazySchema() which guarantees the
// same ZodTypeAny reference per session, so we can cache by identity.
const cache = new WeakMap<ZodTypeAny, JsonSchema7Type>()

export function zodToJsonSchema(schema: ZodTypeAny): JsonSchema7Type {
  const hit = cache.get(schema)
  if (hit) return hit
  const result = toJSONSchema(schema) as JsonSchema7Type
  cache.set(schema, result)
  return result
}
```
用的是 **Zod v4 原生 `toJSONSchema`**，不是第三方 `zod-to-json-schema` 包。全仓库只有这一个转换点。

### 5.3 模型容错：`semanticNumber` / `semanticBoolean`
```ts
// src/utils/semanticNumber.ts（注释原文，删节）
/**
 * Number that also accepts numeric string literals like "30", "-5", "3.14".
 * The model occasionally quotes numbers — `"head_limit":"30"` instead of 30.
 * z.coerce.number() is the wrong fix: it accepts "" or null via JS Number(), masking bugs.
 * Only strings matching /^-?\d+(\.\d+)?$/ are coerced.
 * z.preprocess emits {"type":"number"} to the API schema, so the model is
 * still told this is a number — the string tolerance is invisible client-side
 * coercion, not an advertised input shape.
 */
export function semanticNumber<T extends z.ZodType>(inner: T = z.number() as unknown as T) {
  return z.preprocess((v: unknown) => {
    if (typeof v === 'string' && /^-?\d+(\.\d+)?$/.test(v)) {
      const n = Number(v)
      if (Number.isFinite(n)) return n
    }
    return v
  }, inner)
}
```
`semanticBoolean`（`src/utils/semanticBoolean.ts:22-29`）同理，只认字符串 `'true'`/`'false'`。**设计哲学：客户端偷偷宽容，schema 上仍然严格声明类型。**

### 5.4 逃生口：`inputJSONSchema`
`Tool.ts:397`。当工具的 schema 不是编译期已知的 Zod 时用它：
- **MCP 工具**：`services/mcp/client.ts:1813` — `inputJSONSchema: tool.inputSchema as Tool['inputJSONSchema']`（服务器给的 JSON Schema 直接透传），同时把 `inputSchema` 保持为 `z.object({}).passthrough()`（`tools/MCPTool/MCPTool.ts:14`），这样客户端 `safeParse` 永远放行、真正的校验交给服务器。
- **StructuredOutput 工具**：`tools/SyntheticOutputTool/SyntheticOutputTool.ts:141` — 运行时用 **Ajv** 编译调用方传入的任意 JSON Schema：
  ```ts
  // src/tools/SyntheticOutputTool/SyntheticOutputTool.ts:130-160（删节）
  const ajv = new Ajv({ allErrors: true })
  if (!ajv.validateSchema(jsonSchema)) return { error: ajv.errorsText(ajv.errors) }
  const validateSchema = ajv.compile(jsonSchema)
  return { tool: { ...SyntheticOutputTool, inputJSONSchema: jsonSchema as ToolInputJSONSchema,
    async call(input) { if (!validateSchema(input)) throw ... } } }
  ```

### 5.5 outputSchema：**基本不用**（重要的"没做"）
`Tool.ts:400` 有 `outputSchema?`，几乎每个工具都写了（`FileReadTool.ts:248-332` 是个六分支 `discriminatedUnion`），但它 **从不发给模型**。全部消费点只有 3 处：
- `entrypoints/mcp.ts:68-72` —— `claude mcp serve` 把 CC 自己的工具反向暴露成 MCP server 时用（还得跳过根节点是 `anyOf` 的 union schema，见 issue #8014 的注释）
- `components/messages/UserToolResultMessage/UserToolSuccessMessage.tsx:60` 和 `CollapsedReadSearchContent.tsx:95` —— UI 侧 `safeParse` 反解结果

**也就是说：这些精心写的 outputSchema 主要是 TS 类型来源 + UI 反序列化契约，不是给 LLM 的。**

---

## 6. 序列化：`toolToAPISchema()`（`src/utils/api.ts:119-266`）

```ts
// src/utils/api.ts:147-178（删节）
  const cacheKey =
    'inputJSONSchema' in tool && tool.inputJSONSchema
      ? `${tool.name}:${jsonStringify(tool.inputJSONSchema)}`
      : tool.name
  const cache = getToolSchemaCache()
  let base = cache.get(cacheKey)
  if (!base) {
    const strictToolsEnabled = checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_tool_pear')
    let input_schema = (
      'inputJSONSchema' in tool && tool.inputJSONSchema
        ? tool.inputJSONSchema
        : zodToJsonSchema(tool.inputSchema)
    ) as Anthropic.Tool.InputSchema

    if (!isAgentSwarmsEnabled()) {
      input_schema = filterSwarmFieldsFromSchema(tool.name, input_schema)
    }

    base = { name: tool.name, description: await tool.prompt({...}), input_schema }
```

### 6.1 会话级 schema 冻结（`src/utils/toolSchemaCache.ts`）
```ts
// src/utils/toolSchemaCache.ts:3-12（注释原文）
// Session-scoped cache of rendered tool schemas. Tool schemas render at server
// position 2 (before system prompt), so any byte-level change busts the entire
// ~11K-token tool block AND everything downstream. GrowthBook gate flips
// (tengu_tool_pear, tengu_fgts), MCP reconnects, or dynamic content in
// tool.prompt() all cause this churn. Memoizing per-session locks the schema
// bytes at first render — mid-session GB refreshes no longer bust the cache.
const TOOL_SCHEMA_CACHE = new Map<string, CachedSchema>()
```
**核心洞见：工具块在 wire 上排在 system prompt 之前（position 2），任何一个字节变化都会作废 ~11K token 的工具块 + 后面所有东西。** 所以第一次渲染出来的 bytes 就锁死，中途 GrowthBook 刷新、MCP 重连都不许改。

cacheKey 里带 `inputJSONSchema` 的原因写在 `api.ts:142-146`：StructuredOutput 多个实例共享名字 `'StructuredOutput'` 但 schema 各不相同，只按名字缓存会返回旧 schema —— **"5.4% → 51% 错误率（PR#25424）"**。

### 6.2 逐字段裁剪
| 字段 | 行号 | 条件 |
|---|---|---|
| `strict: true` | `api.ts:185-192` | `tengu_tool_pear` gate ∧ `tool.strict === true` ∧ `modelSupportsStructuredOutputs(model)`。只有 7 个工具声明 `strict: true`：Bash / Read / Edit / Write / Grep / TodoWrite / PowerShell |
| `eager_input_streaming: true` | `api.ts:199-206` | 只在 `getAPIProvider() === 'firstParty'` ∧ `isFirstPartyAnthropicBaseUrl()` ∧（`tengu_fgts` ∨ `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING`）。注释：不开 FGTS 时 API 会**缓冲完整的工具参数**再发 `input_json_delta`，大输入会卡好几分钟（GH#32742） |
| `defer_loading: true` | `api.ts:224-226` | per-request，见 §7 |
| `cache_control` | `api.ts:228-230` | per-request |

### 6.3 Beta kill switch（一个很漂亮的 choke point）
```ts
// src/utils/api.ts:243-259
  if (isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS)) {
    const allowed = new Set(['name', 'description', 'input_schema', 'cache_control'])
    const stripped = Object.keys(schema).filter(k => !allowed.has(k))
    if (stripped.length > 0) {
      logStripOnce(stripped)
      return {
        name: schema.name,
        description: schema.description,
        input_schema: schema.input_schema,
        ...(schema.cache_control && { cache_control: schema.cache_control }),
      }
    }
  }
```
注释（`api.ts:232-242`）解释得很清楚：LiteLLM / Bedrock 代理网关会用 `"Extra inputs are not permitted"` 拒绝 `defer_loading` 这类字段。**与其在每个字段的 gate 里判断 provider，不如在所有工具 schema 必经的这一个点上做白名单剥离——连未来新增的字段也一并覆盖。**

### 6.4 swarm 字段隐藏
```ts
// src/utils/api.ts:87-90
const SWARM_FIELDS_BY_TOOL: Record<string, string[]> = {
  [EXIT_PLAN_MODE_V2_TOOL_NAME]: ['launchSwarm', 'teammateCount'],
  [AGENT_TOOL_NAME]: ['name', 'team_name', 'mode'],
}
```
`filterSwarmFieldsFromSchema()`（`api.ts:96-117`）在运行时从 JSON Schema 的 `properties` 里 `delete` 掉这几个 key —— **同一个 Zod schema，两种对外形态**。

---

## 7. Tool Search / `defer_loading`：工具太多怎么办

`src/utils/toolSearch.ts`（757 行）+ `src/tools/ToolSearchTool/`。

### 7.1 哪些工具会被 defer
```ts
// src/tools/ToolSearchTool/prompt.ts:62-108（删节）
export function isDeferredTool(tool: Tool): boolean {
  if (tool.alwaysLoad === true) return false          // MCP 可用 _meta['anthropic/alwaysLoad'] 反悔
  if (tool.isMcp === true) return true                // MCP 工具默认全部 defer
  if (tool.name === TOOL_SEARCH_TOOL_NAME) return false
  if (feature('FORK_SUBAGENT') && tool.name === AGENT_TOOL_NAME) { ... return false }
  if ((feature('KAIROS')||feature('KAIROS_BRIEF')) && tool.name === BRIEF_TOOL_NAME) return false
  ...
  return tool.shouldDefer === true
}
```
声明 `shouldDefer: true` 的内置工具有 ~20 个：WebFetch / WebSearch / NotebookEdit / TodoWrite / AskUserQuestion / EnterPlanMode / ExitPlanModeV2 / TaskCreate/Get/Update/Stop / TaskOutput / Cron* / Config / ExitWorktree / ListMcpResources / RemoteTrigger …
**不 defer 的（turn-1 必须可见的核心）**：Bash / Read / Edit / Write / Glob / Grep / Agent / Skill / ToolSearch。

另有 LSP 的动态 defer：`services/api/claude.ts:783-793` `shouldDeferLspTool()` —— LSP 初始化没完成时先 defer，好了再放进来。

### 7.2 模式与阈值
```ts
// src/utils/toolSearch.ts:163-198（注释原文）
 *   ENABLE_TOOL_SEARCH    Mode
 *   auto / auto:1-99      tst-auto
 *   true / auto:0         tst
 *   false / auto:100      standard
 *   (unset)               tst (default: always defer MCP and shouldDefer tools)
```
- `DEFAULT_AUTO_TOOL_SEARCH_PERCENTAGE = 10`（`toolSearch.ts:49`）—— deferred 工具超过 context window 的 **10%** 就开 tool search
- `CHARS_PER_TOKEN = 2.5`（`toolSearch.ts:99`）—— token counting API 不可用时的字符 fallback
- `DEFAULT_UNSUPPORTED_MODEL_PATTERNS = ['haiku']`（`toolSearch.ts:204`）—— **haiku 不支持 `tool_reference` block**，负向判定（新模型默认支持）
- 三方代理防护：`ENABLE_TOOL_SEARCH` 未设置 ∧ provider=firstParty ∧ base URL 不是官方域名 → 关掉（`toolSearch.ts:299-311`，引用 issue #30912 / CC-457 / CC-330）

### 7.3 ToolSearchTool 自己的搜索算法
`tools/ToolSearchTool/ToolSearchTool.ts`。输入 schema（`:21-33`）：`{ query: string, max_results?: number = 5 }`。

两种查询：
1. `select:A,B,C`（`:363`，正则 `/^select:(.+)$/i`）—— 直接按名取。找不到就在**全量工具集**里再找一次（"已加载的工具 select 一下是无害 no-op，避免模型重试churn"，`:359-362`）。
2. 关键词打分（`searchToolsWithKeywords`，`:186-303`）：
   ```
   精确 part 命中 : MCP +12 / 内置 +10
   part 子串命中  : MCP +6  / 内置 +5
   full name 兜底 : +3（仅当 score 仍为 0）
   searchHint 命中: +4   ← 词边界正则
   description 命中: +2  ← 词边界正则
   ```
   `+term` 前缀 = 必需词（先做 AND 预过滤，`:232-256`）。`parseToolName()`（`:130-161`）把 `mcp__server__action` 拆成 parts，把 CamelCase 拆成词。

返回值是 **`tool_reference` content block**，让服务端把完整 schema 展开进模型上下文：
```ts
// src/tools/ToolSearchTool/ToolSearchTool.ts:456-465
    return {
      type: 'tool_result',
      tool_use_id: toolUseID,
      content: content.matches.map(name => ({
        type: 'tool_reference' as const,
        tool_name: name,
      })),
    } as unknown as ToolResultBlockParam
```
（注意那个 `as unknown as` —— SDK 类型里没有 `tool_reference`，是 beta 形状。）

### 7.4 模型没 ToolSearch 就调 deferred 工具怎么办
`services/tools/toolExecution.ts:583-597` 的 `buildSchemaNotSentHint()` —— zod 校验失败时，如果这个工具**不在 discovered 集合里**，就在错误里追加一段自解释：
```
This tool's schema was not sent to the API — it was not in the discovered-tool set derived from message history.
Without the schema in your prompt, typed parameters (arrays, numbers, booleans) get emitted as strings and the client-side parser rejects them.
Load the tool first: call ToolSearch with query "select:<name>", then retry this call.
```
**这是把"排障文档"直接写进错误信息里给模型看。**

---

## 8. 工具粒度设计

`src/tools/` 下 **54 个目录**。工具名（`grep "_TOOL_NAME = '"`）：

```
Agent(别名 Task) AskUserQuestion Bash Brief Config CronCreate CronDelete CronList
Edit EnterPlanMode EnterWorktree ExitPlanMode ExitWorktree Glob Grep LSP
ListMcpResourcesTool NotebookEdit PowerShell REPL Read RemoteTrigger SendMessage
SendUserMessage Skill Sleep StructuredOutput Task TaskCreate TaskGet TaskList
TaskOutput TaskStop TaskUpdate TeamCreate TeamDelete TodoWrite ToolSearch
WebFetch WebSearch Write discover_skills send_user_file snip terminal_capture
verify_plan_execution workflow
```

粒度规律：
1. **动词粒度（细）**：CRUD 各自一个工具 —— `TaskCreate` / `TaskGet` / `TaskList` / `TaskUpdate` / `TaskStop` 是 5 个独立工具而不是一个带 `action` 参数的工具。Cron 也是 `CronCreate`/`CronDelete`/`CronList` 三个。`EnterPlanMode`/`ExitPlanMode`、`EnterWorktree`/`ExitWorktree` 成对。**理由推测：细粒度工具的权限规则和 `isReadOnly`/`isDestructive` 语义才能精确（`TaskGet` 只读，`TaskUpdate` 写）。**
2. **元工具（粗）**：把"无限多的能力"折叠成一个工具槽位
   - `Skill` —— 所有 slash command / skill 通过一个 `{skill: string}` 参数分发（`SkillTool.ts:291-299`）
   - `Agent` —— 所有子代理类型通过 `subagent_type` 分发
   - `ToolSearch` —— 把 N 个 MCP 工具折叠成 1 个
   - `workflow`、`REPL`（REPL 甚至把 Bash/Read/Edit/Glob/Grep/Agent 全部吞进 VM，见 `REPL_ONLY_TOOLS`，`tools.ts:314-323`）
3. **命名不统一**：内置工具是 PascalCase（`Read`、`Bash`），但 KAIROS/实验工具是 snake_case（`discover_skills`、`send_user_file`、`terminal_capture`、`verify_plan_execution`、`workflow`、`snip`）。**这是明显的一致性缺口。**
4. **子代理白名单**（`src/constants/tools.ts`）：
   - `ALL_AGENT_DISALLOWED_TOOLS`（`:36-46`）：TaskOutput / ExitPlanModeV2 / EnterPlanMode / Agent（非 ant）/ AskUserQuestion / TaskStop / workflow —— 防递归 + 主线程抽象
   - `ASYNC_AGENT_ALLOWED_TOOLS`（`:55-71`）：白名单制，只有 15 个
   - `COORDINATOR_MODE_ALLOWED_TOOLS`（`:107-112`）：协调者只有 Agent / TaskStop / SendMessage / StructuredOutput 四个
   - `:90-102` 有一段坦率的 TODO 注释列出"为什么 blocked"和"以后要开"

---

## 9. 工具 description / prompt 的写法讲究

### 9.1 结构：每个工具一个 `prompt.ts`
```
tools/XxxTool/
  XxxTool.ts(x)   ← buildTool({...})
  prompt.ts       ← 名字常量 + description 文本 + 模板函数
  constants.ts    ← 有时把名字单独拎出来（打破循环依赖）
  UI.tsx          ← Ink 渲染
```
工具名一律定义成常量（`export const FILE_READ_TOOL_NAME = 'Read'`，`FileReadTool/prompt.ts:5`），注释写明理由：**"Use a string constant for tool names to avoid circular dependencies"**。

### 9.2 写法规律（从 Read / Grep / Bash 三个样本归纳）

**a) 交叉引用其他工具名，且用常量插值**
```ts
// src/tools/GrepTool/prompt.ts:6-17
export function getDescription(): string {
  return `A powerful search tool built on ripgrep

  Usage:
  - ALWAYS use ${GREP_TOOL_NAME} for search tasks. NEVER invoke \`grep\` or \`rg\` as a ${BASH_TOOL_NAME} command. The ${GREP_TOOL_NAME} tool has been optimized for correct permissions and access.
  - Supports full regex syntax (e.g., "log.*Error", "function\\s+\\w+")
  - Filter files with glob parameter (e.g., "*.js", "**/*.tsx") or type parameter (e.g., "js", "py", "rust")
  - Output modes: "content" shows matching lines, "files_with_matches" shows only file paths (default), "count" shows match counts
  - Use ${AGENT_TOOL_NAME} tool for open-ended searches requiring multiple rounds
  - Pattern syntax: Uses ripgrep (not grep) - literal braces need escaping (use \`interface\\{\\}\` to find \`interface{}\` in Go code)
  - Multiline matching: By default patterns match within single lines only. For cross-line patterns like \`struct \\{[\\s\\S]*?field\`, use \`multiline: true\`
`
}
```
特征：`ALWAYS` / `NEVER` 大写命令式；**给理由**（"optimized for correct permissions"）；**具体到易错点**（Go 的 `interface{}` 要转义）；**指路到别的工具**（开放式搜索用 Agent）。

**b) 参数级 prompt 可以很长，甚至塞 few-shot**
```ts
// src/tools/BashTool/BashTool.tsx:230-240
  description: z.string().optional().describe(`Clear, concise description of what this command does in active voice. Never use words like "complex" or "risk" in the description - just describe what it does.

For simple commands (git, npm, standard CLI tools), keep it brief (5-10 words):
- ls → "List files in current directory"
- git status → "Show working tree status"
- npm install → "Install package dependencies"

For commands that are harder to parse at a glance (piped commands, obscure flags, etc.), add enough context to clarify what it does:
- find . -name "*.tmp" -exec rm {} \\; → "Find and delete all .tmp files recursively"
- git reset --hard origin/main → "Discard all local changes and match remote main"
- curl -s url | jq '.data[]' → "Fetch JSON from URL and extract data array elements"`),
```
**一个可选参数的 `.describe()` 里放了 6 个 few-shot 例子。**

**c) 运行时插值 + 条件分支**
```ts
// src/tools/FileReadTool/prompt.ts:27-49（删节）
export function renderPromptTemplate(lineFormat, maxSizeInstruction, offsetInstruction): string {
  return `Reads a file from the local filesystem. You can access any file directly by using this tool.
Assume this tool is able to read all files on the machine. ...
Usage:
- The file_path parameter must be an absolute path, not a relative path
- By default, it reads up to ${MAX_LINES_TO_READ} lines starting from the beginning of the file${maxSizeInstruction}
${offsetInstruction}
${lineFormat}
- This tool allows Claude Code to read images (eg PNG, JPG, etc). ...${
    isPDFSupported() ? '\n- This tool can read PDF files (.pdf). ... Maximum 20 pages per request.' : ''
  }
...`
}
```
```ts
// src/tools/FileReadTool/FileReadTool.ts:347-360
  async prompt() {
    const limits = getDefaultFileReadingLimits()
    const maxSizeInstruction = limits.includeMaxSizeInPrompt
      ? `. Files larger than ${formatFileSize(limits.maxSizeBytes)} will return an error; use offset and limit for larger files`
      : ''
    const offsetInstruction = limits.targetedRangeNudge ? OFFSET_INSTRUCTION_TARGETED : OFFSET_INSTRUCTION_DEFAULT
    return renderPromptTemplate(pickLineFormatInstruction(), maxSizeInstruction, offsetInstruction)
  },
```
→ **prompt 本身是 A/B 实验的载体**（`OFFSET_INSTRUCTION_DEFAULT` vs `OFFSET_INSTRUCTION_TARGETED`，`prompt.ts:17-21`；`pickLineFormatInstruction()`）。这也是为什么 §6.1 要做会话级冻结——不冻结的话 GrowthBook 中途翻转会炸 cache。

**d) 动态列表要有预算**
`SkillTool` 的 prompt 要列出所有可用 skill：
```ts
// src/tools/SkillTool/prompt.ts:20-28
export const SKILL_BUDGET_CONTEXT_PERCENT = 0.01   // 技能列表拿 1% context window
export const CHARS_PER_TOKEN = 4
export const DEFAULT_CHAR_BUDGET = 8_000           // Fallback: 1% of 200k × 4

// Per-entry hard cap. The listing is for discovery only — the Skill tool loads
// full content on invoke, so verbose whenToUse strings waste turn-1 cache_creation
// tokens without improving match rate.
export const MAX_LISTING_DESC_CHARS = 250
```
**每条 skill 描述硬砍到 250 字符，整个列表 1% context window。** MCP 工具 description 上限 `MAX_MCP_DESCRIPTION_LENGTH = 2048`（`services/mcp/client.ts:218`），超了截断加 `'… [truncated]'`。

**e) system prompt 层面还有一段"怎么用工具"的元指导**
`src/constants/prompts.ts:269-317` `getUsingYourToolsSection()`：
- "Do NOT use Bash to run commands when a relevant dedicated tool is provided. Using dedicated tools allows the user to better understand and review your work. **This is CRITICAL** to assisting the user:" + 逐条映射（read→Read not cat/head/tail/sed；edit→Edit not sed/awk；create→Write not heredoc；search files→Glob not find/ls；search content→Grep not grep/rg）
- 并行调用指导："You can call multiple tools in a single response. If you intend to call multiple tools and there are no dependencies between them, make all independent tool calls in parallel."

`getActionsSection()`（`prompts.ts:255`）则是一整段关于"可逆性 / blast radius"的行为准则——**不是工具 description，但和工具语义强耦合**（对应 `isDestructive`）。

---

## 10. 返回值结构化与裁剪（三级防线）

### 10.1 类型链
```
tool.call() → ToolResult<Output>{ data, newMessages?, contextModifier?, mcpMeta? }
  → tool.mapToolResultToToolResultBlockParam(data, toolUseID) → ToolResultBlockParam
    → processToolResultBlock() / processPreMappedToolResultBlock()  [toolResultStorage.ts:205/232]
      → maybePersistLargeToolResult()                               [toolResultStorage.ts:272]
        → { type:'tool_result', tool_use_id, content: string | ContentBlock[] , is_error? }
```
`mapToolResultToToolResultBlockParam` 是**模型面**的序列化；`renderToolResultMessage` 是**人面**的渲染。两者完全分离。Bash 的实现（`BashTool.tsx:555-623`）体现得最清楚：
```ts
    return {
      tool_use_id: toolUseID,
      type: 'tool_result',
      content: [processedStdout, errorMessage, backgroundInfo].filter(Boolean).join('\n'),
      is_error: interrupted
    };
```
即：**stdout / stderr / 背景任务提示三段拼成一个字符串**，不是结构化 JSON。（结构化只走 `structuredContent` 分支，`BashTool.tsx:568-574`。）

### 10.2 第 1 级：工具自己截断
Bash 用 `EndTruncatingAccumulator`（`utils/stringUtils.ts:140`）在流式收集时就截。Read 用 `maxTokens` / `maxSizeBytes` 自限（`fileReadingLimits`）。

### 10.3 第 2 级：单条结果落盘（persistence）
```ts
// src/constants/toolLimits.ts
export const DEFAULT_MAX_RESULT_SIZE_CHARS = 50_000   // 系统级硬顶
export const MAX_TOOL_RESULT_TOKENS = 100_000
export const BYTES_PER_TOKEN = 4
export const MAX_TOOL_RESULT_BYTES = 400_000
export const MAX_TOOL_RESULTS_PER_MESSAGE_CHARS = 200_000
export const TOOL_SUMMARY_MAX_LENGTH = 50
```
每个工具声明 `maxResultSizeChars`：
| 工具 | 值 | 出处 |
|---|---|---|
| **Read** | **`Infinity`** | `FileReadTool.ts:342` |
| Grep | `20_000` | `GrepTool.ts:164` |
| Bash / PowerShell | `30_000` | `BashTool.tsx:424` / `PowerShellTool.tsx:275` |
| McpAuth | `10_000` | `McpAuthTool.ts:71` |
| 其余（~30 个） | `100_000` | |

有效阈值：
```ts
// src/utils/toolResultStorage.ts:55-78
export function getPersistenceThreshold(toolName: string, declaredMaxResultSizeChars: number): number {
  // Infinity = hard opt-out. Read self-bounds via maxTokens; persisting its
  // output to a file the model reads back with Read is circular. Checked
  // before the GB override so tengu_satin_quoll can't force it back on.
  if (!Number.isFinite(declaredMaxResultSizeChars)) return declaredMaxResultSizeChars
  const overrides = getFeatureValue_CACHED_MAY_BE_STALE<Record<string, number> | null>('tengu_satin_quoll', {})
  const override = overrides?.[toolName]
  if (typeof override === 'number' && Number.isFinite(override) && override > 0) return override
  return Math.min(declaredMaxResultSizeChars, DEFAULT_MAX_RESULT_SIZE_CHARS)
}
```
→ **声明 100_000 的工具实际阈值是 `min(100k, 50k) = 50k`。** Read 的 `Infinity` 是硬 opt-out，理由是"把 Read 的输出落盘让模型再用 Read 读回来是循环"。

超阈值 → `persistToolResult()`（`:137`）写到 `<projectDir>/<sessionId>/tool-results/<toolUseId>.{txt,json}`，用 `flag: 'wx'`（存在就跳过，避免 microcompact 重放时重写），模型看到：
```ts
// src/utils/toolResultStorage.ts:189-199
export function buildLargeToolResultMessage(result: PersistedToolResult): string {
  let message = `${PERSISTED_OUTPUT_TAG}\n`      // '<persisted-output>'
  message += `Output too large (${formatFileSize(result.originalSize)}). Full output saved to: ${result.filepath}\n\n`
  message += `Preview (first ${formatFileSize(PREVIEW_SIZE_BYTES)}):\n`   // PREVIEW_SIZE_BYTES = 2000
  message += result.preview
  message += result.hasMore ? '\n...\n' : '\n'
  message += PERSISTED_OUTPUT_CLOSING_TAG
  return message
}
```
`generatePreview()`（`:339-356`）在 2000 字节内找**最后一个换行**切（若该换行位于 >50% 处），避免切在半行中间。

**空结果特判**（一个很好的 bug 修复注释）：
```ts
// src/utils/toolResultStorage.ts:280-295
  // inc-4586: Empty tool_result content at the prompt tail causes some models
  // (notably capybara) to emit the \n\nHuman: stop sequence and end their turn
  // with zero output. ... Inject a short marker so the model always has something to react to.
  if (isToolResultContentEmpty(content)) {
    logEvent('tengu_tool_empty_result', { toolName: ... })
    return { ...toolResultBlock, content: `(${toolName} completed with no output)` }
  }
```

### 10.4 第 3 级：单条 user message 的聚合预算
`enforceToolResultBudget()`（`toolResultStorage.ts:769`）。限额 `MAX_TOOL_RESULTS_PER_MESSAGE_CHARS = 200_000`（可被 GrowthBook `tengu_hawthorn_window` 覆盖，`:421-434`）。

**为什么需要**（`toolLimits.ts:36-48`）：单个工具的 50k 上限挡不住"10 个并行工具 × 40k = 400k 挤在一个 user message 里"。

设计精髓在**决策冻结**：
```ts
// src/utils/toolResultStorage.ts:390-393
export type ContentReplacementState = {
  seenIds: Set<string>                  // 见过的 tool_use_id：命运锁死
  replacements: Map<string, string>     // 已替换的：存精确的 preview 字符串
}
```
`partitionByPriorDecision()`（`:649`）把候选分成 `mustReapply` / `frozen` / `fresh` 三堆。已替换的每轮**直接从 Map 取字符串重放**（零 I/O、字节完全一致、不会失败）；已见但未替换的**永远不会被替换**（否则破 prompt cache）。`selectFreshToReplace()`（`:675`）只在 fresh 里按 size 降序挑，直到降到限额下。

替换记录 `ContentReplacementRecord`（`:475-479`）写进 transcript，resume 时重建：
> `replacement` is the exact string the model saw — stored rather than derived on resume so code changes to the preview template, size formatting, or path layout can't silently break prompt cache.

query.ts 调用时会把 `maxResultSizeChars` 非有限（即 Read）的工具排除：
```ts
// src/query.ts:389-393
      new Set(
        toolUseContext.options.tools
          .filter(t => !Number.isFinite(t.maxResultSizeChars))
          .map(t => t.name),
      ),
```

### 10.5 第 4 级（时间维度）：microcompact
老的 tool_result 内容被清空成 `TOOL_RESULT_CLEARED_MESSAGE = '[Old tool result content cleared]'`（`toolResultStorage.ts:34`），见 `services/compact/microCompact.ts`。

---

## 11. 执行链路（注册表如何被消费）

`services/tools/toolOrchestration.ts:19` `runTools()`：
```ts
// src/services/tools/toolOrchestration.ts:7-12
function getMaxToolUseConcurrency(): number {
  return parseInt(process.env.CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY || '', 10) || 10
}
```
`partitionToolCalls()` 按 `isConcurrencySafe(input)` 把 tool_use 块切成**连续同类分区**：safe 的一批 `runToolsConcurrently()`（并发上限 10），unsafe 的走 `runToolsSerially()`。`contextModifier` **只对非并发安全的工具生效**（`Tool.ts:329` 注释），并发批次里的 modifier 要排队到批次结束后统一 apply（`toolOrchestration.ts:31-70`）。

`services/tools/toolExecution.ts:599` `checkPermissionsAndCallTool()` 的顺序：
```ts
// src/services/tools/toolExecution.ts:614-615
  // Validate input types with zod (surprisingly, the model is not great at generating valid input)
  const parsedInput = tool.inputSchema.safeParse(input)
```
1. **zod safeParse** → 失败返回 `<tool_use_error>InputValidationError: ...</tool_use_error>`（`formatZodValidationError()`，`utils/toolErrors.ts:66`，把 missing / unrecognized_keys / type-mismatch 三类拆开成人话）+ 可能追加 schema-not-sent hint（§7.4）
2. **`tool.validateInput?.()`** → 失败返回 `<tool_use_error>{message}</tool_use_error>`
3. 防御性剥离 `_simulatedSedEdit`（`toolExecution.ts:756-760` 附近）
4. hooks（PreToolUse）+ `canUseTool` 权限
5. `tool.call()`
6. PostToolUse hooks → `addToolResult()` → `processToolResultBlock()`

---

## 12. MCP 工具接入

### 12.1 入站：MCP server → Tool 对象
`services/mcp/client.ts:1743` `fetchToolsForClient()`（`memoizeWithLRU` 包裹）：
```ts
// src/services/mcp/client.ts:1766-1817（删节）
      return toolsToProcess
        .map((tool): Tool => {
          const fullyQualifiedName = buildMcpToolName(client.name, tool.name)
          return {
            ...MCPTool,                                   // ← 以 MCPTool 为基底，逐字段覆盖
            name: skipPrefix ? tool.name : fullyQualifiedName,
            mcpInfo: { serverName: client.name, toolName: tool.name },
            isMcp: true,
            searchHint: typeof tool._meta?.['anthropic/searchHint'] === 'string'
                ? tool._meta['anthropic/searchHint'].replace(/\s+/g, ' ').trim() || undefined
                : undefined,
            alwaysLoad: tool._meta?.['anthropic/alwaysLoad'] === true,
            async description() { return tool.description ?? '' },
            async prompt() {
              const desc = tool.description ?? ''
              return desc.length > MAX_MCP_DESCRIPTION_LENGTH
                ? desc.slice(0, MAX_MCP_DESCRIPTION_LENGTH) + '… [truncated]'
                : desc
            },
            isConcurrencySafe() { return tool.annotations?.readOnlyHint ?? false },
            isReadOnly()        { return tool.annotations?.readOnlyHint ?? false },
            isDestructive()     { return tool.annotations?.destructiveHint ?? false },
            isOpenWorld()       { return tool.annotations?.openWorldHint ?? false },
            inputJSONSchema: tool.inputSchema as Tool['inputJSONSchema'],
            async checkPermissions() {
              return { behavior: 'passthrough' as const, message: 'MCPTool requires permission.',
                suggestions: [{ type: 'addRules', rules: [{ toolName: fullyQualifiedName, ruleContent: undefined }],
                  behavior: 'allow', destination: 'localSettings' }] }
            },
            async call(args, context, _canUseTool, parentMessage, onProgress) { ... },
          }
        })
```
关键映射：
- **MCP `annotations` → CC 的行为分类**：`readOnlyHint` → `isReadOnly` + `isConcurrencySafe`；`destructiveHint` → `isDestructive`；`openWorldHint` → `isOpenWorld`。**annotations 是 MCP 协议里少数直接影响 CC 调度/权限的东西。**
- **Anthropic 私有 `_meta` 扩展**：`_meta['anthropic/searchHint']`、`_meta['anthropic/alwaysLoad']`。前者会 `replace(/\s+/g,' ')` 折叠空白，注释解释："`_meta` is open to external MCP servers, and a newline here would inject orphan lines into the deferred-tool list"（**防注入**）。
- **名字规范化**：`buildMcpToolName(server, tool)` → `` `mcp__${normalizeNameForMCP(server)}__${normalizeNameForMCP(tool)}` ``（`services/mcp/mcpStringUtils.ts:50`）。`CLAUDE_AGENT_SDK_MCP_NO_PREFIX=1` 时用原名（可覆盖内置工具），但 `mcpInfo` 仍保留原始 server/tool，`getToolNameForPermissionCheck()`（`mcpStringUtils.ts:64-71`）保证权限规则永远按全限定名匹配——**"deny 规则 `Write` 不能误伤一个叫 Write 的 MCP 工具"**。
- **权限一律 `passthrough`**：MCP 工具没有内置权限逻辑，全部交给通用权限系统 + 附带 `addRules` 建议。
- **`sanitize`**：`recursivelySanitizeUnicode(result.tools)`（`client.ts:1758`）。
- server 类型：`stdio | sse | sse-ide | http | ws | sdk`（`services/mcp/types.ts:24`），`sdk` 是进程内 SDK MCP server。
- 结果透传 `mcpMeta: { _meta, structuredContent }`（`client.ts:1885` 附近 → `Tool.ts:331-335`），给 SDK 消费者。

### 12.2 出站：`claude mcp serve`（把 CC 工具反向暴露成 MCP）
`src/entrypoints/mcp.ts:59-96`：
```ts
  server.setRequestHandler(ListToolsRequestSchema, async (): Promise<ListToolsResult> => {
    const toolPermissionContext = getEmptyToolPermissionContext()
    const tools = getTools(toolPermissionContext)
    return { tools: await Promise.all(tools.map(async tool => {
      let outputSchema: ToolOutput | undefined
      if (tool.outputSchema) {
        const convertedSchema = zodToJsonSchema(tool.outputSchema)
        // MCP SDK requires outputSchema to have type: "object" at root level
        // Skip schemas with anyOf/oneOf at root (from z.union, z.discriminatedUnion, etc.)
        // See: https://github.com/anthropics/claude-code/issues/8014
        if (typeof convertedSchema === 'object' && convertedSchema !== null &&
            'type' in convertedSchema && convertedSchema.type === 'object') {
          outputSchema = convertedSchema as ToolOutput
        }
      }
      return { ...tool,
        description: await tool.prompt({ getToolPermissionContext: async () => toolPermissionContext, tools, agents: [] }),
        inputSchema: zodToJsonSchema(tool.inputSchema) as ToolInput,
        outputSchema }
    })) }
  })
```
**这是仓库里唯一真正使用 `outputSchema` 序列化的地方。**

### 12.3 MCP 工具的 token 成本可观测
`utils/api.ts:530-604` 每个 session 统计一次 `tengu_context_size`：`mcp_tools_count` / `mcp_servers_count` / `mcp_tools_tokens` / `non_mcp_tools_count` / `non_mcp_tools_tokens`，用 `roughTokenCountEstimation(jsonStringify(schema))` 本地估算（"avoids N API calls per session"）。

---

## 13. Prompt cache 是整个工具系统的隐藏主线

把散落各处的注释串起来，会发现**"工具 schema 的字节稳定性"是 tool registry 设计的第一约束**：

1. `getAllBaseTools()` 必须和 Statsig `claude_code_global_system_caching` dynamic config 同步（`tools.ts:190-192`）
2. `assembleToolPool()` 分区排序，保住 built-in 前缀（`tools.ts:354-361`）
3. `toolSchemaCache` 会话级冻结整个 base schema（`toolSchemaCache.ts:3-12`）
4. `zodToJsonSchema` 用 WeakMap by identity，靠 `lazySchema` 保证引用稳定
5. `backfillObservableInput` 只改副本，绝不改 API-bound input（`Tool.ts:474-480`）
6. `ContentReplacementState` 把 tool_result 替换决策永久冻结，preview 字符串原样存盘（`toolResultStorage.ts:372-393`, `:465-479`）
7. `promptCacheBreakDetection.ts:215-217` 把工具 schema hash 进快照，但**排除 defer_loading 的工具**（"the API strips them from the prompt, so they never affect the actual cache key"，`claude.ts:1461-1466`）

---

## 14. "没做"或"做得很轻"的地方（如实记录）

1. **没有真正的注册表对象/插件机制**。工具是硬编码数组。第三方扩展工具的**唯一**途径是 MCP。没有 `registerTool()` API，没有本地 JS 插件加载工具。
2. **`outputSchema` 不发给模型**。工具输出没有 schema 契约给 LLM，只有自由文本 / 内容块。（唯一例外是 `StructuredOutput` 这个专门的工具。）
3. **工具版本化 = `aliases` 数组**。没有 semver、没有 deprecation 期、没有 schema 迁移，就是"多认一个旧名字"。
4. **命名不一致**：PascalCase 与 snake_case 混用。
5. **权限默认 allow**（`TOOL_DEFAULTS.checkPermissions`）—— 工具级默认放行，安全依赖上层规则引擎，不是工具自身。
6. **`toAutoClassifierInput` 默认 `''`**——新工具如果忘了覆盖，就自动从安全分类器的视野里消失。这是**有意的 fail-open**，注释里明说"security-relevant tools must override"。
7. **`Tool` 接口把 UI 渲染和模型契约焊死在一起**（50+ 字段里一半是 React 渲染）。想在非 Ink 环境复用工具，得把 `renderXxx` 全部 stub 掉。
8. **`description()` / `prompt()` 命名极易混淆**，且部分工具（Grep）把长文档写在 `description()` 里——历史包袱可见。

---

## 15. 值得抄的设计（Surprises）

1. **`getPersistenceThreshold` 的 `Infinity` = hard opt-out，且检查在 GrowthBook override 之前**——防止远程配置把一个逻辑上循环的行为打开。
2. **空 tool_result 会让某些模型直接吐 `\n\nHuman:` 停止序列**（inc-4586）→ 注入 `(ToolName completed with no output)`。这是纯血的 harness 经验。
3. **beta 字段白名单 choke point**（`api.ts:243`）：与其到处判断 provider，不如在唯一出口做正向白名单，连未来字段都覆盖。
4. **`semanticNumber` 的"schema 严格、客户端宽容"**：`z.preprocess` 在 JSON Schema 里仍输出 `{"type":"number"}`，模型被告知的是严格类型，容错是不可见的。
5. **`buildSchemaNotSentHint`**：把排障指令写进 tool_use_error 里，让模型自己 `select:` 加载缺失的工具再重试。
6. **ToolSearch 的 `select:` 对已加载工具是 no-op 而非报错**——"harmless no-op that lets the model proceed without retry churn"。反复出现的设计原则：**宁可无害地满足模型的错误请求，也不要让它进入重试循环。**
7. **`searchHint` 的 A/B 结论被写进注释**：`formatDeferredToolLine`（`ToolSearchTool/prompt.ts:110-117`）——"Search hints are not rendered — the hints A/B (exp_xenhnnmn0smrx4, stopped Mar 21) showed no benefit."**失败实验的结论留在代码里。**
8. **SkillTool 的 1% context 预算 + 250 字符/条硬顶**，理由是"listing 只为发现，Skill 工具调用时才加载全文，冗长的 whenToUse 浪费 turn-1 的 cache_creation token 却不提升匹配率"。
9. **`extractSearchText` 的 "phantom vs under-count"**：允许漏计，不允许幻觉——并有专门的 render-fidelity 测试（`test/utils/transcriptSearch.renderFidelity.test.tsx`）捕获漂移。
