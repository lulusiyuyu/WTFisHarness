# 专题 09：Tracing & Evaluation（追踪与评测）

> 目标仓库：`claudecode-src`（`@anthropic-ai/claude-code` 逆向还原源码）
> 本笔记回答：每一步如何被记录？记录了哪些字段？有没有 run-level 完成判定？有没有 harness-level 评测套件？数据如何回流改进 harness？
> 所有结论均指向 `文件:行号`（相对 `claudecode-src/`）。

---

## 0. 一句话结论

Claude Code 有**极其厚重的"追踪/遥测"层**（4 条并行管线：JSONL transcript / OpenTelemetry / 第一方 tengu_* 事件 / Perfetto），字段覆盖 token、耗时、TTFT、成本、工具、错误、权限决策；有清晰的 **run-level 完成判定**（query loop 的 terminal reason + SDK `result` 消息）。**但仓库里没有任何 benchmark/eval 套件**——评测是"外挂"的：源码只留了 `SWE_BENCH_*` 环境变量注入点和 `CLAUBBIT` CI 环境开关，真正的评分逻辑在仓库之外。数据通过 **BigQuery（`raw_statsig_internal_tools.events` / `claude_code/metrics`）+ GrowthBook/Statsig A/B 实验 + 反馈问卷/transcript 分享**回流给 Anthropic 改进 harness。

---

## 1. 全景：四条并行的"记录"管线

| 管线 | 目的地 | 谁能看到 | 核心文件 |
|---|---|---|---|
| **JSONL transcript** | `~/.claude/projects/<slug>/<sessionId>.jsonl` 逐行追加 | 本地（resume/recovery 用） | `utils/sessionStorage.ts`、schema 在 `types/logs.ts` |
| **OpenTelemetry（metrics + log-events + traces）** | 客户自建的 OTLP endpoint / Prometheus / console | **客户**（企业自托管遥测） | `utils/telemetry/instrumentation.ts` |
| **第一方 analytics 事件（`tengu_*`）** | Anthropic 的 BigQuery（经 Datadog + `/api/event_logging/batch`） | **Anthropic** | `services/analytics/*` |
| **Perfetto trace** | `~/.claude/traces/trace-<session-id>.json` | 本地（ant-only 性能剖析） | `utils/telemetry/perfettoTracing.ts` |

关键区分：**OTel 是给客户的**（`CLAUDE_CODE_ENABLE_TELEMETRY`），**tengu_* 是给 Anthropic 的**（默认开，除非隐私开关关闭）。两者共享很多字段但走完全不同的 provider，代码里刻意隔离（`firstPartyEventLogger.ts:358-361` 注释："kept separate from customer telemetry logs to ensure internal events don't leak to customer endpoints and vice versa"）。

---

## 2. JSONL Transcript —— 落盘的"每一步"

transcript 是逐行 JSONL，每个 append 是一个 `Entry`。schema 定义在 `types/logs.ts:297-317`，是一个巨大的 discriminated union：`TranscriptMessage | SummaryMessage | CustomTitleMessage | AiTitleMessage | LastPromptMessage | TaskSummaryMessage | TagMessage | ... | AttributionSnapshotMessage | ContextCollapseCommitEntry | ...`。

- `SerializedMessage`（`types/logs.ts:8-17`）是每条消息落盘的形态，附带：`cwd`、`userType`、`entrypoint`（区分 cli/sdk-ts/sdk-py）、`sessionId`、`timestamp`、`version`、`gitBranch`、`slug`。
- `TranscriptMessage`（`types/logs.ts:221-231`）额外带 `parentUuid`/`logicalParentUuid`（消息 DAG）、`isSidechain`（子代理侧链）、`agentId`、`promptId`（**关键：`promptId` 与 OTel 的 `prompt.id` 关联**，把磁盘 transcript 和遥测串起来，见注释 230）。
- Token/cost **不是**单独字段落盘——它们在 `message.message.usage`（Anthropic SDK 的 `Usage`）里随 assistant 消息一起序列化。成本在内存里由 `cost-tracker.ts` 累加，不逐消息落盘。
- 特殊的"归因快照" `AttributionSnapshotMessage`（`types/logs.ts:208-219`）落盘了 Claude 写了多少字符（`claudeContribution`）、`promptCount`、`permissionPromptCount`、`escapeCount`（ESC 取消权限的次数）——这是一种细粒度的行为审计。

写入侧：`utils/sessionStorage.ts` 的 `getTranscriptPath()`、`appendEntry()`；子代理写独立 `agent-<agentId>.jsonl`。`MAX_TRANSCRIPT_READ_BYTES = 50MB`（recon 记录 @229）。

---

## 3. OpenTelemetry 管线（客户可见）

### 3.1 初始化与三种信号

入口 `utils/telemetry/instrumentation.ts::initializeTelemetry()`（@421）。三种信号各自独立配置：

```ts
// utils/telemetry/instrumentation.ts:69-71
const DEFAULT_METRICS_EXPORT_INTERVAL_MS = 60000
const DEFAULT_LOGS_EXPORT_INTERVAL_MS = 5000
const DEFAULT_TRACES_EXPORT_INTERVAL_MS = 5000
```

- **总开关**：`isTelemetryEnabled()` = `CLAUDE_CODE_ENABLE_TELEMETRY` 为真（`instrumentation.ts:324-326`）。
- Exporter 类型由 `OTEL_METRICS_EXPORTER` / `OTEL_LOGS_EXPORTER` / `OTEL_TRACES_EXPORTER` 决定，支持 `console` / `otlp`（grpc、http/json、http/protobuf 三种协议，懒加载以省 1.2MB）/ `prometheus`（`instrumentation.ts:130-322`）。
- **metrics 永远开**（内部指标），logs 仅在 telemetry 开时开，traces 仅在 `telemetryEnabled && isEnhancedTelemetryEnabled()` 时开（`instrumentation.ts:628`）。
- 关停有超时保护：`CLAUDE_CODE_OTEL_SHUTDOWN_TIMEOUT_MS`（默认 2000ms，`instrumentation.ts:529`）；flush 超时 `CLAUDE_CODE_OTEL_FLUSH_TIMEOUT_MS`（默认 5000，@714）。
- ant 用户从 `ANT_OTEL_*` 前缀变量拷贝配置（`bootstrapTelemetry()` @88-111）。metrics 默认 temporality = `delta`（@114-116）。

### 3.2 Metrics —— 8 个 counter（这是"记录了哪些聚合指标"的核心）

在 `bootstrap/state.ts::setMeter()`（@948-987）里集中定义了 8 个 counter：

```ts
// bootstrap/state.ts:955-986
STATE.sessionCounter    = createCounter('claude_code.session.count', ...)          // CLI 会话数
STATE.locCounter        = createCounter('claude_code.lines_of_code.count', ...)    // 增/删行数（type=added/removed）
STATE.prCounter         = createCounter('claude_code.pull_request.count', ...)     // 创建的 PR 数
STATE.commitCounter     = createCounter('claude_code.commit.count', ...)           // git commit 数
STATE.costCounter       = createCounter('claude_code.cost.usage', { unit: 'USD' })  // 花费
STATE.tokenCounter      = createCounter('claude_code.token.usage', { unit: 'tokens' }) // token（type=input/output/cacheRead/cacheCreation）
STATE.codeEditToolDecisionCounter = createCounter('claude_code.code_edit_tool.decision', ...) // Edit/Write/NotebookEdit 的 accept/reject
STATE.activeTimeCounter = createCounter('claude_code.active_time.total', { unit: 's' })  // 活跃时长（type=user/cli）
```

counter 的 `.add()` 每次都会**重新拉取一遍全局属性**（`init.ts::createAttributedCounter` @314-331），保证 user/session/org 维度是最新的。递增点：
- token/cost：`cost-tracker.ts:291-301`，按 `{model, speed}` 打标，token 再按 `type: input/output/cacheRead/cacheCreation` 分维度。
- LOC：`utils/diff.ts:72-73`（`type: added/removed`）。
- commit/PR：`tools/shared/gitOperationTracking.ts:210/226/255/275`。
- code-edit 决策：`hooks/toolPermission/permissionLogging.ts:216` + `services/tools/toolExecution.ts:975`（headless 模式补记）。
- active time：`utils/activityManager.ts:73/118`（`type: user` vs `cli`）。
- session：`init.ts:338`。

### 3.3 OTel Log-Events —— 10 种事件（"每一步"的事件流）

事件通过 `utils/telemetry/events.ts::logOTelEvent(eventName, metadata)`（@21）发出，body 为 `claude_code.${eventName}`（@72）。每个事件自动带：`getTelemetryAttributes()` + `event.name` + `event.timestamp`（ISO）+ `event.sequence`（单调递增序号 @8）+ `prompt.id`（@50）。全量事件名（grep 得到，10 种）：

```
api_error, api_request, feedback_survey, hook_execution_complete,
hook_execution_start, system_prompt, tool, tool_decision, tool_result, user_prompt
```

各事件的字段：
- **`user_prompt`**（`utils/processUserInput/processTextPrompt.ts:52`）：`prompt_length`、`prompt`（默认 `<REDACTED>`，除非 `OTEL_LOG_USER_PROMPTS`，见 `events.ts:17-19`）、`prompt.id`。
- **`api_request`**（`services/api/logging.ts:718`）：`model`、`input_tokens`、`output_tokens`、`cache_read_tokens`、`cache_creation_tokens`、`cost_usd`、`duration_ms`、`speed`。
- **`api_error`**（`services/api/logging.ts:368`）：`model`、`error`、`status_code`、`duration_ms`、`attempt`、`speed`。
- **`tool_result`**（`toolExecution.ts:1381`）：`tool_name`、`success`、`duration_ms`、`tool_parameters`（JSON）、`tool_input`、`tool_result_size_bytes`、`decision_source`、`decision_type`、`mcp_server_scope`。
- **`tool_decision`**（`toolExecution.ts:962`）：`decision`（accept/reject）、`source`、`tool_name`。
- **`system_prompt` / `tool`**（beta tracing 专用，去重后一次性打全文，`betaSessionTracing.ts:275/319`）。

`getTelemetryAttributes()`（`utils/telemetryAttributes.ts:29`）给**每条**事件/指标附：`user.id`、`session.id`（可关，`OTEL_METRICS_INCLUDE_SESSION_ID` 默认真）、`app.version`（默认假）、`organization.id`、`user.email`、`user.account_uuid`（`OTEL_METRICS_INCLUDE_ACCOUNT_UUID` 默认真）、`terminal.type`。基数控制默认表在 `telemetryAttributes.ts:10-14`。

### 3.4 Traces —— Span 层级（Session Tracing）

`utils/telemetry/sessionTracing.ts` 提供了一套完整的 span API，span 类型（`SpanType` @49-55）：`interaction | llm_request | tool | tool.blocked_on_user | tool.execution | hook`。层级：**interaction（根，一次"用户输入→回答"）→ llm_request / tool → tool.blocked_on_user / tool.execution**。用 `AsyncLocalStorage` 维护父子关系（@69-75），并用 `WeakRef` + 30 分钟 TTL 清理孤儿 span（`SPAN_TTL_MS = 30*60*1000` @79，清理 interval @100-120）。

- `startInteractionSpan(userPrompt)`（@176）：`user_prompt`（默认 REDACTED）、`user_prompt_length`、`interaction.sequence`；结束时 `interaction.duration_ms`（@263）。
- `startLLMRequestSpan(model, ...)`（@274）/ `endLLMRequestSpan(span, metadata)`（@353）：metadata 是**token/耗时/错误的最全字段集合**——`inputTokens`、`outputTokens`、`cacheReadTokens`、`cacheCreationTokens`、`success`、`statusCode`、`error`、`attempt`、`modelOutput`、`thinkingOutput`、`hasToolCall`、`ttftMs`（time-to-first-token）、`requestSetupMs`、`attemptStartTimes[]`（每次重试的起始时间，用于画重试子 span）。注释特别强调并行请求必须传具体 span 以免"响应挂错请求"（@342-352）。
- `startToolSpan`（@466）/ `endToolSpan(toolResult, resultTokens)`（@691）：`duration_ms`、`result_tokens`。
- `startToolBlockedOnUserSpan`（@526）/ `endToolBlockedOnUserSpan(decision, source)`（@577）：记录**等用户批准权限的时长** + 决策（reject/allow）+ 来源。
- `startHookSpan(hookEvent, hookName, numHooks, hookDefinitions)`（@844）/ `endHookSpan`（@887）：`num_success`、`num_blocking`、`num_non_blocking_error`、`num_cancelled`。
- 开关：`isEnhancedTelemetryEnabled()`（@126）优先级 = env override (`CLAUDE_CODE_ENHANCED_TELEMETRY_BETA`) > ant build > GrowthBook gate `enhanced_telemetry_beta`。

### 3.5 Beta Detailed Tracing —— 把完整内容打进 span

`utils/telemetry/betaSessionTracing.ts` 是一条**独立、更详细**的 debug 路径，走 `BETA_TRACING_ENDPOINT`（不是 OTLP endpoint），需 `ENABLE_BETA_TRACING_DETAILED=1`（@78-98）。它会记录 system prompt 全文、model output、（ant-only）thinking output、tool 输入输出、`new_context`（每轮增量上下文）。可见性矩阵在文件头注释 @12-20。
- `MAX_CONTENT_SIZE = 60 * 1024`（60KB，Honeycomb 限制 @70），超长截断加 `[TRUNCATED - Content exceeds 60KB limit]`。
- 用 SHA-256 短哈希（12 位）去重（`seenHashes` @48）：system prompt / tool schema **每个唯一哈希只打一次全文**（@267、@314），省带宽。
- `new_context` 用 per-agent 的 `lastReportedMessageHash`（@59）算 delta，只发本轮新增消息。

---

## 4. 第一方 Analytics 事件（`tengu_*`）—— 给 Anthropic 的

### 4.1 发送 API 与队列

`services/analytics/index.ts::logEvent(eventName, metadata)`（@133）。设计上**零依赖**避免循环 import；sink 未挂载前事件进队列（`eventQueue` @81），`attachAnalyticsSink()` 后异步排空（@95-123）。有个巧妙的类型体操：metadata **只允许 `boolean | number | undefined`**（`LogEventMetadata` @61），字符串必须显式断言成 `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`（@19）才能进——**编译期强制人工核对"这不是代码/文件路径"**，防止意外泄露源码。另有 `AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED`（@33）+ `_PROTO_*` key 走 PII 特权列（`stripProtoFields` @45）。

### 4.2 路由：Datadog + 1P

`services/analytics/sink.ts::logEventImpl`（@48）：先采样（`shouldSampleEvent`），再 fan-out 到 **Datadog**（gate `tengu_log_datadog_events` @20，会 strip `_PROTO_*`）和 **1P event logger**（收全量 payload）。

### 4.3 采样、批量、回传端点

`services/analytics/firstPartyEventLogger.ts`：
- **采样**：`tengu_event_sampling_config`（GrowthBook 动态配置 @38）按事件名给 `sample_rate`（0-1），`shouldSampleEvent`（@57）随机决定丢弃；被采样的事件在 metadata 里加 `sample_rate` 字段。
- **回传**：批量导出到 `/api/event_logging/batch`（@211），批参数来自 `tengu_1p_event_batch_config`（@87），默认 `scheduledDelayMillis=10000`、`maxExportBatchSize=200`、`maxQueueSize=8192`（@300-302）。
- **每个 1P 事件的信封**（`logEventTo1PAsync` @156）：`event_name`、`event_id`（UUID）、`core_metadata`、`user_metadata`、`event_metadata`、`user_id`。
- **GrowthBook 实验曝光也回传**：`logGrowthBookExperimentTo1P`（@255）发 `growthbook_experiment` 事件（`experiment_id`、`variation_id`、`account_uuid`、`session_id`…）——**这是把"实验分组"和"结果指标"在 BQ 里 join 的关键**。

### 4.4 API 层的 tengu_* 事件（token/耗时/成本的主战场）

`services/api/logging.ts` 是记录"每次模型调用"的核心：
- `logAPIQuery` → `tengu_api_query`（@196）：`model`、`messagesLength`、`temperature`、`provider`、`betas`、`permissionMode`、`querySource`、`queryChainId`/`queryDepth`（子代理链追踪）、`thinkingType`、`effortValue`、`fastMode`、`buildAgeMins`。
- `logAPISuccess` → `tengu_api_success`（@463）：**字段极全**——`inputTokens`、`outputTokens`、`cachedInputTokens`、`uncachedInputTokens`、`durationMs`、`durationMsIncludingRetries`、`attempt`、`ttftMs`、`costUSD`、`stop_reason`、`isNonInteractiveSession`、`print`、`isTTY`、`querySource`、`gateway`（检测 litellm/helicone/portkey/… 见 @66-105）、`globalCacheStrategy`、`textContentLength`、`thinkingContentLength`、`toolUseContentLengths`、`timeSinceLastApiCallMs`、`isPostCompaction`。
- `logAPIError` → `tengu_api_error`（@304）：`error`、`status`、`errorType`、`messageCount`、`messageTokens`、`durationMs`、`attempt`、`requestId`、`clientRequestId`（`x-client-request-id`，供 API 团队服务端日志比对 @296-301）、`gateway`、`didFallBackToNonStreaming`。
- 这些函数**同时**发 OTel 事件（`api_request`/`api_error` @718/@368）和结束 LLM span（`endLLMRequestSpan` @764/@378）——三管线一处触发。

### 4.5 工具层的 tengu_* 事件

`services/tools/toolExecution.ts`：
- `tengu_tool_use_success`（@1331）：`toolName`（`sanitizeToolNameForAnalytics` 脱敏）、`isMcp`、`durationMs`、`preToolHookDurationMs`、`toolResultSizeBytes`、`fileExtension`、`queryChainId`、`queryDepth`、`mcpServerType`/`mcpServerBaseUrl`。
- `tengu_tool_use_error`（@372/635/691）、`tengu_tool_use_cancelled`（@416）、`tengu_tool_use_progress`（@522）、`tengu_tool_use_can_use_tool_rejected`（@1001）/`_allowed`（@1105）。
- 每个工具调用都被 `startToolSpan`（@909）+ `startToolBlockedOnUserSpan`（@914）包裹，记录权限等待耗时（`permissionDurationMs` @932）。

### 4.6 事件的最终形态：生成的 proto schema

`types/generated/events_mono/claude_code/v1/claude_code_internal_event.ts` 是 protoc 生成的 `ClaudeCodeInternalEvent`（@80）——**tengu_* 事件落到 BQ 的强类型契约**。文件头注释直接写明源表：

```
// claude_code_internal_event.ts:78
Source table: proj-product-data-nhme.raw_statsig_internal_tools.events
```

字段包括：`event_name`、`client_timestamp`、`model`、`session_id`、`user_type`、`betas`、`env`（`EnvironmentMetadata`，含 platform/node_version/is_ci/is_github_action/wsl_version/arch/… @22-61）、`entrypoint`、`is_interactive`、`process`（进程内存/CPU，ant-only @96-100）、`additional_metadata`（**event-specific 字段的 JSON blob** @101-106）、`auth`、`device_id`，以及 swarm 归因 `agent_id`/`parent_session_id`/`agent_type`/`team_name`、`skill_name`/`plugin_name`。**最关键的是 SWE-bench 字段**（见 §6）。

---

## 5. Perfetto —— 本地性能剖析（ant-only）

`utils/telemetry/perfettoTracing.ts`（文件头注释 @1-24）：生成 Chrome Trace Event 格式，写到 `~/.claude/traces/trace-<session-id>.json`，`ui.perfetto.dev` 打开。开关 `CLAUDE_CODE_PERFETTO_TRACE=1`（或路径），周期写 `CLAUDE_CODE_PERFETTO_WRITE_INTERVAL_S`。记录：**agent 层级（swarm 父子）、API 请求（TTFT/TTLT/prompt 长度/cache 统计/msg ID/投机标志）、工具执行（名字/耗时/token）、等用户输入的时长**。与 OTel 独立（`instrumentation.ts:453` 无条件初始化）。这是**给开发 harness 的人剖析单次 run 的火焰图工具**。

---

## 6. Run-level 完成判定 —— 有，且很明确

### 6.1 Query loop 的 terminal reason

`query.ts::queryLoop` 的 `while(true)` 每次退出都 `return { reason: ... }`。全部 terminal reason（grep 得到）：
```
blocking_limit(646) / image_error(977,1175) / model_error(996) / aborted_streaming(1051)
prompt_too_long(1175,1182) / completed(1264,1357) / stop_hook_prevented(1279)
aborted_tools(1515) / hook_stopped(1520) / max_turns(1711)
```
过程中还发完成类 tengu 事件：`tengu_token_budget_completed`（@1349）、`tengu_max_tokens_escalate`（@1204）、`tengu_model_fallback_triggered`（@932）、`tengu_query_error`（@959）。

### 6.2 SDK `result` 消息 —— 对外的"run 完成"结算单

`QueryEngine.ts` 在 submitMessage 末尾 yield 一个 `type: 'result'` 消息（print/SDK 模式的最后一条）：

```ts
// QueryEngine.ts:618-637
yield {
  type: 'result',
  subtype: 'success',
  is_error: false,
  duration_ms: Date.now() - startTime,
  duration_api_ms: getTotalAPIDuration(),
  num_turns: messages.length - 1,
  result: resultText ?? '',
  stop_reason: null,
  session_id: getSessionId(),
  total_cost_usd: getTotalCost(),
  usage: this.totalUsage,
  modelUsage: getModelUsage(),
  permission_denials: this.permissionDenials,
  fast_mode_state: getFastModeState(...),
  uuid: randomUUID(),
}
```

result 的 `subtype` 枚举（run 结束的判定分类）：`success`、`error_max_budget_usd`（@983，`maxBudgetUsd` 超预算）、`error_max_structured_output_retries`（@1026，`MAX_STRUCTURED_OUTPUT_RETRIES` 默认 5）、`error_max_turns`、`error_during_execution`（`cli/print.ts:2429`）。字段里 `duration_ms`/`duration_api_ms`/`num_turns`/`total_cost_usd`/`usage`/`modelUsage`/`permission_denials` 就是**一次 run 的完整结算指标**——这正是 SWE-bench 之类外部 harness 会解析的东西。

### 6.3 "编辑是否引入错误"的自检（弱 eval）

`services/diagnosticTracking.ts::DiagnosticTrackingService`：编辑文件**前**抓 baseline 诊断（`beforeFileEdited` @135），编辑**后**取新增诊断（`getNewDiagnostics` @188），差集作为"Claude 的编辑引入了哪些新报错"喂回上下文。这是 harness 层面唯一的"结果正确性"自动信号（依赖 IDE/LSP，通过 MCP 的 `getDiagnostics`）。`MAX_DIAGNOSTICS_SUMMARY_CHARS = 4000`（@12）。

---

## 7. Harness-level 评测（benchmark/eval 套件）—— 仓库里"没做"，是外挂

**没有任何 eval/benchmark 目录**（`find src -iname "*eval*"` 只命中 `modeValidation`/`imageValidation` 之类无关文件；无 SWE-bench 运行器、无 pass@k 评分、无 golden test 断言）。这是一个**重要的负向发现**：Claude Code 仓库本身**不包含**评测框架。评测是通过以下"注入点"由外部 harness 驱动的：

### 7.1 SWE-bench 注入点（最硬的证据）

`ClaudeCodeInternalEvent` proto（@115-118）预留了三个字段：
```ts
/** SWE-bench fields */
swe_bench_run_id, swe_bench_instance_id, swe_bench_task_id
```
它们从**环境变量**读取并盖到**每条**内部事件的 core metadata 上：
```ts
// services/analytics/metadata.ts:722-724
sweBenchRunId:      process.env.SWE_BENCH_RUN_ID || '',
sweBenchInstanceId: process.env.SWE_BENCH_INSTANCE_ID || '',
sweBenchTaskId:     process.env.SWE_BENCH_TASK_ID || '',
```
含义：当外部 SWE-bench harness 跑 Claude Code 时，设好这三个 env，则**所有 tengu_* 遥测都带上 run/instance/task ID**，Anthropic 就能在 BQ 里把"每个 SWE-bench 任务实例"的 token/耗时/工具用法/错误 join 到最终"是否解决"的评分上。评分本身（apply patch → 跑测试 → 判定）在仓库外。

### 7.2 CLAUBBIT —— CI/benchmark 环境开关

`interactiveHelpers.tsx:130-131`：`if (!isEnvTruthy(process.env.CLAUBBIT))` 才做权限检查——即 **`CLAUBBIT` 环境下跳过权限交互**（跑自动化 benchmark 时不能卡在权限弹窗）。proto 里也有 `is_claubbit`（`metadata.ts:595`、schema @30）用于 BQ 里区分 benchmark 会话 vs 真实用户会话。

### 7.3 VCR —— 测试用的 API 录制/回放（不是 eval，但相关）

`services/vcr.ts`：`shouldUseVCR()`（@24）在 `NODE_ENV=test` 或 ant + `FORCE_VCR` 时开。用 SHA 哈希请求做 fixture 缓存/回放（`withFixture`），让单测能确定性地重放模型响应。这是**测试基础设施**，保证 harness 逻辑可回归测试，但不评测模型质量。

---

## 8. 数据如何回流去改进 harness

这是整个遥测体系的**目的**。四条回流路径：

### 8.1 BigQuery 指标/事件（离线分析）

- **Metrics** → `BigQueryMetricsExporter`（`utils/telemetry/bigqueryExporter.ts`）POST 到 `https://api.anthropic.com/api/claude_code/metrics`（@47），每 5 分钟一批（`instrumentation.ts:332`）。仅对 API 客户 / C4E / Team 用户开（`isBigQueryMetricsEnabled` @336-347）。刻意用 `DELTA` temporality（@246-251，注释警告"别改成 CUMULATIVE，会毁掉 CC Productivity metrics dashboard"——**说明有一个内部生产力仪表盘直接吃这些数据**）。有企业级 opt-out（`checkMetricsEnabled` @105）和 trust dialog 门槛（@94）。
- **Events** → 经 1P batch endpoint 落到 `raw_statsig_internal_tools.events`（proto 注释 @78）。这是产品团队分析"哪个工具慢、哪种错误多、哪次改动让 token 涨了"的原始表。

### 8.2 GrowthBook / Statsig A/B 实验（在线迭代 harness 的机制）

这是**"改 harness → 灰度 → 看指标 → 决策"闭环**的核心：
- 几乎所有新行为都 gate 在 `feature('X')`（编译期）或 GrowthBook/Statsig gate（运行时 `tengu_*`）后面。
- 实验分组（variation）通过 `logGrowthBookExperimentTo1P`（`firstPartyEventLogger.ts:255`）作为 `growthbook_experiment` 事件回传，`experiment_id` + `variation_id` + `session_id` 让 BQ 能把**同一实验的不同分支**与 §4.4/§8.1 的结果指标关联——即"A/B 测 harness 改动对 token/成功率的影响"。
- 连遥测本身的参数都能远程调：采样率（`tengu_event_sampling_config`）、批量参数（`tengu_1p_event_batch_config`，长会话会热更新，`reinitialize1PEventLoggingIfConfigChanged` @407）、Datadog 开关（`tengu_log_datadog_events`）、kill switch（`sinkKillswitch.ts`）。

### 8.3 用户反馈问卷 + Transcript 分享（人工标注回流）

`components/FeedbackSurvey/useFeedbackSurvey.tsx`：
- 配置 `tengu_feedback_survey_config`（@58），默认 `probability: 0.005`、`minUserTurnsBeforeFeedback: 5`、`minTimeBeforeFeedbackMs: 600000`（@30-39）——即低概率、满足 turn/时间门槛后弹 👍/👎。
- 响应发 `tengu_feedback_survey_event`（`event_type: appeared/responded`，带 `last_assistant_message_id`）+ OTel `feedback_survey`（@96-122）。
- 打分后按概率（`tengu_bad/good_survey_transcript_ask_config`）弹"是否分享完整 transcript"（`submitTranscriptShare` @124-143）——**这是把真实失败/成功会话的完整对话回流给 Anthropic 做质量分析/训练信号的直接通道**（受 ZDR `allow_product_feedback` 策略约束 @136）。

### 8.4 Skill 改进问卷 / 内部审计事件

- `hooks/useSkillImprovementSurvey.ts`：针对 skill 的定向反馈回流。
- ant-only 内部事件：`services/internalLogging.ts::logPermissionContextForAnts`（@71）发 `tengu_internal_record_permission_context`，带 k8s namespace、container ID、完整权限上下文——用于内部调试权限系统。

---

## 9. 隐私 / 门控 一览（记录会在哪些情况被关掉）

- `services/analytics/config.ts::isAnalyticsDisabled()`（@19）：`NODE_ENV=test` / Bedrock / Vertex / Foundry / `isTelemetryDisabled()`（隐私级 no-telemetry / essential-traffic）任一 → 关 1P analytics。
- OTel：`CLAUDE_CODE_ENABLE_TELEMETRY` 未设 → 关 logs/traces（metrics 内部仍在）。
- 用户 prompt / 工具内容默认脱敏：`OTEL_LOG_USER_PROMPTS`（`events.ts:14`）、`OTEL_LOG_TOOL_CONTENT`（`sessionTracing.ts:738`）不设则打 `<REDACTED>`。
- 测试环境事件直接丢（`events.ts:38`）。
- BQ metrics 有 org 级 opt-out + trust dialog 门槛。

---

## 10. 给写 HTML 的人的"金句/数字"清单

- **4 条管线**：JSONL transcript / OTel / tengu_* (1P) / Perfetto。
- **8 个 OTel counter**：session / lines_of_code / pull_request / commit / cost(USD) / token(tokens) / code_edit_tool.decision / active_time(s)。
- **10 种 OTel event**：user_prompt / api_request / api_error / tool / tool_result / tool_decision / system_prompt / hook_execution_start / hook_execution_complete / feedback_survey。
- **6 种 span**：interaction / llm_request / tool / tool.blocked_on_user / tool.execution / hook。
- **最全字段集**在 `endLLMRequestSpan` metadata（token 四类 + ttftMs + requestSetupMs + attemptStartTimes + statusCode + error）和 `tengu_api_success`（durationMs / durationMsIncludingRetries / cost / stop_reason / cache 明细）。
- **run 完成判定**：query loop terminal reason（11 种）+ SDK result subtype（success / error_max_turns / error_max_budget_usd / error_max_structured_output_retries / error_during_execution）。
- **无 eval 套件**；靠 `SWE_BENCH_RUN_ID/INSTANCE_ID/TASK_ID` env 打标 + `CLAUBBIT` 跳权限，评分在仓库外。
- **回流**：BQ（`raw_statsig_internal_tools.events` / `api/claude_code/metrics`）+ GrowthBook A/B 曝光 join + 反馈问卷/transcript 分享。DELTA temporality 喂"CC Productivity metrics dashboard"。
- **有趣设计**：`AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 用 `never` 类型在编译期强制人工核对不泄露源码；60KB Honeycomb 截断 + SHA 哈希去重只发一次全文；`prompt.id` 把磁盘 transcript 和遥测串联。
