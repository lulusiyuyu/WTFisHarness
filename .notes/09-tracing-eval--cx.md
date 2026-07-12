# Codex — 专题 09：Tracing & Evaluation（追踪与评测）

> 结论先行：Codex 的"每一步记录"能力**非常重**（OTel metrics/logs/traces + app-server 业务分析事件 + JSONL rollout + opt-in 本地 trace bundle，四条通道并行），字段极其细致（token 分类、耗时分段、工具来源、错误码、审批决策）。但**harness-level 的自动化评测（benchmark/eval/SWE-bench/pass@k/任务成功率打分）在本仓库里几乎不存在**——整个 workspace 只有一个 `divan` 微基准量 `codex --help` 的启动延迟。"run-level 完成判定"存在但很轻量（就是 turn 结束时发一个 `TurnComplete` 事件 + 是否带 `error`），没有"任务是否达成目标"的语义判定。数据回流是**产品遥测回 OpenAI 后端**，不是仓库内的自改进闭环。

---

## 0. 四条并行的记录通道（先建立全局观）

| 通道 | crate | 落点 | 是否上传 | 默认开关 |
|---|---|---|---|---|
| **OTel**（metrics/logs/traces） | `codex-rs/otel` | OTLP endpoint / Statsig | 是（release 下 Statsig 默认开） | log/trace 默认 `None`，metrics 默认 `Statsig`（但 debug build 强制关） |
| **Analytics**（app-server 业务事件） | `codex-rs/analytics` | `<base_url>/codex/analytics-events/events`（Codex 后端） | 是 | 仅当登录用 codex 后端 + `analytics_enabled != false` |
| **Rollout JSONL**（会话转录/持久化） | `codex-rs/rollout` | `~/.codex/sessions/rollout-*.jsonl` | 否（本地） | 总是 |
| **Rollout-trace**（诊断 bundle） | `codex-rs/rollout-trace` | 本地 bundle 目录 | 否（明确 README 声明不上传） | opt-in，需 `CODEX_ROLLOUT_TRACE_ROOT` |

前两条是"遥测/评测原料"，后两条一条是持久化、一条是深度调试。本专题重点是前两条，后两条与专题 07（持久化）有重叠，这里只讲它们作为"记录"手段的部分。

---

## 1. OTel 通道：provider / exporter / 路由

### 1.1 三种 exporter，三条独立管线

`OtelSettings` 把 log/trace/metrics 三个 exporter **分开配置**，可以各自独立开关：

```rust
// codex-rs/otel/src/config.rs:50
pub struct OtelSettings {
    pub environment: String,
    pub service_name: String,
    pub service_version: String,
    pub codex_home: PathBuf,
    pub exporter: OtelExporter,          // logs
    pub trace_exporter: OtelExporter,    // traces
    pub metrics_exporter: OtelExporter,  // metrics
    pub runtime_metrics: bool,
    pub span_attributes: BTreeMap<String, String>,
    pub tracestate: BTreeMap<String, BTreeMap<String, String>>,
}
```

`OtelExporter` 有四种：`None` / `Statsig` / `OtlpGrpc{endpoint,headers,tls}` / `OtlpHttp{endpoint,headers,protocol,tls}`（`otel/src/config.rs:87`）。

**默认值**（`config/src/types.rs:579` `impl Default for OtelConfig`）：
```rust
// codex-rs/config/src/types.rs:582
log_user_prompt: false,
environment: DEFAULT_OTEL_ENVIRONMENT.to_owned(),  // = "dev"  (types.rs:47)
exporter: OtelExporterKind::None,        // logs 默认关
trace_exporter: OtelExporterKind::None,  // traces 默认关
metrics_exporter: OtelExporterKind::Statsig,  // metrics 默认 Statsig
```

**Statsig 是内置默认 metrics 目的地**（OpenAI 自用）：`otel/src/config.rs:9`
```rust
pub(crate) const STATSIG_OTLP_HTTP_ENDPOINT: &str = "https://ab.chatgpt.com/otlp/v1/metrics";
pub(crate) const STATSIG_API_KEY_HEADER: &str = "statsig-api-key";
pub(crate) const STATSIG_API_KEY: &str = "client-MkRuleRQBd6qakfnDYqJVR9JuXcY57Ljly3vi5JVUIO";
```
关键防线：`resolve_exporter()` 在 **debug 构建下把 Statsig 强制降级为 None**，本地开发/测试不会外发遥测（`otel/src/config.rs:20`）：
```rust
OtelExporter::Statsig => {
    if cfg!(debug_assertions) {
        return OtelExporter::None;
    }
    OtelExporter::OtlpHttp { endpoint: STATSIG_OTLP_HTTP_ENDPOINT.to_string(), ... }
}
```
另外 metrics 还被 `analytics_enabled` 二次门控：`core/src/otel_init.rs:70` —— 若 `analytics_enabled == false` 则 `metrics_exporter` 直接置 `None`。

### 1.2 provider 装配（tracing_subscriber 分层）

`OtelProvider::from()`（`otel/src/provider.rs:77`）根据三个 exporter 是否为 `None` 分别建 logger / tracer / metrics；三者全 `None` 时返回 `Ok(None)`（不安装任何全局状态）。装配后通过两个 `tracing_subscriber::Layer` 接进订阅器：
- `logger_layer()`（`provider.rs:156`）→ `OpenTelemetryTracingBridge`，`filter_fn(log_export_filter)`
- `tracing_layer()`（`provider.rs:167`）→ `tracing_opentelemetry::layer()`，`filter_fn(trace_export_filter)`

### 1.3 关键设计：log-only vs trace-safe 两个 target（隐私分流）

这是本仓库遥测最值得学习的一处。同一条业务事件用 tracing 的 `target` 字段路由到两条不同通道，**log 通道可含敏感原文，trace 通道只留脱敏聚合量**：

```rust
// codex-rs/otel/src/targets.rs:1
pub(crate) const OTEL_TARGET_PREFIX: &str = "codex_otel";
pub(crate) const OTEL_LOG_ONLY_TARGET: &str = "codex_otel.log_only";
pub(crate) const OTEL_TRACE_SAFE_TARGET: &str = "codex_otel.trace_safe";
```
过滤规则（`provider.rs:184`）：
```rust
pub fn log_export_filter(meta) -> bool { is_log_export_target(meta.target()) }   // 前缀 codex_otel 且不是 trace_safe
pub fn trace_export_filter(meta) -> bool { meta.is_span() || is_trace_safe_target(meta.target()) }  // span 或 trace_safe
```
两个宏（`otel/src/events/shared.rs:4` / `:24`）分别打到两个 target，公共字段自动附加：`event.timestamp / conversation.id / app.version / auth_mode / originator / user.account_id / user.email / terminal.type / model / slug`。注意 **`user.account_id`/`user.email` 只在 log_only 宏里加**（`shared.rs:15-16`），trace_event 不带这些 PII。`log_and_trace_event!`（`shared.rs:42`）把一段事件同时发两路，用 `common/log/trace` 三块区分共享字段与各自专属字段。

---

## 2. "每一步如何被记录" —— SessionTelemetry 事件清单与字段

`SessionTelemetry`（`otel/src/events/session_telemetry.rs:106`）是业务事件的统一入口，`new()` 在 `core/src/session/session.rs:813` 构造，`log_user_prompts` 取自 `config.otel.log_user_prompt`（默认 false）。它同时管理 metrics client（`with_metrics`）。以下是它记录的每一类"步骤"（全部带上 §1.3 的公共字段）：

| 方法 / 事件名 | 触发时机 | 记录的关键字段 | 源 |
|---|---|---|---|
| `conversation_starts` `codex.conversation_starts` | 会话开始（`session.rs:854`） | provider_name、auth.env_*、reasoning_effort、reasoning_summary、context_window、auto_compact_token_limit、approval_policy、sandbox_policy、mcp_server_count | `session_telemetry.rs:469` |
| `record_api_request` `codex.api_request` | 每次 HTTP 请求 | duration_ms、http.response.status_code、error.message、attempt、endpoint、auth.request_id、auth.cf_ray、auth.agent_id/task_id、大量 auth.env_* | `session_telemetry.rs:542` |
| `record_websocket_connect/request` | WS 连接/请求 | duration_ms、status、success、connection_reused、error | `session_telemetry.rs:608` / `:664` |
| `log_sse_event` / `sse_event_completed` `codex.sse_event` | 每个 SSE 事件 | event.kind、duration_ms、input/output/cached/reasoning/tool token_count、ttft_ms、service_tier、model_reasoning_effort | `session_telemetry.rs:796` / `:921` |
| `user_prompt` `codex.user_prompt` | 用户输入 | prompt_length、prompt（**受 log_user_prompts 门控，否则 `[REDACTED]`**）、text/image/local_image_input_count（trace 侧只留计数，不留原文） | `session_telemetry.rs:949` |
| `tool_decision` `codex.tool_decision` | 工具审批决策 | tool_name、call_id、decision、source（`AutomatedReviewer`/`Config`/`User`） | `session_telemetry.rs:992` |
| `sandbox_outcome` `codex.sandbox_outcome` | 沙箱执行结果 | tool_name、call_id、outcome、initial_duration_ms、escalated_duration_ms（升级重试耗时） | `session_telemetry.rs:1009` |
| `tool_result_with_tags` `codex.tool_result` | 每个工具调用完成 | tool_name、call_id、arguments、duration_ms、success、output、mcp_server、tool_origin(`builtin`/`mcp`)；trace 侧只留 arguments_length/output_length/output_line_count | `session_telemetry.rs:1102` |
| `record_turn_ttft` `codex.turn_ttft` | 首 token | duration_ms | `session_telemetry.rs:249` |
| `record_startup_phase` `codex.startup_phase` | 启动分阶段 | startup.phase、startup.status、duration_ms | `session_telemetry.rs:224` |
| `record_plugin_install_*` | 插件安装引导 | tool_type/id/name、response_action、user_confirmed、completed | `session_telemetry.rs:263` / `:288` |
| `record_responses`（span record） | 每个 responses 流事件 | 往当前 span 打 `gen_ai.usage.input_tokens` / `cache_read.input_tokens` / `output_tokens` / `codex.usage.reasoning_output_tokens` / `total_tokens` | `session_telemetry.rs:431` |

**token 字段的规范化命名**遵循 OTel GenAI 语义约定（`gen_ai.usage.input_tokens` 等），这点做得很正规。

`tool_result_with_tags` 里 trace 侧特意**不记录 arguments/output 原文，只记录长度和行数**（`session_telemetry.rs:1136`），再次体现 log/trace 隐私分流。

调用点举例：审批决策在 `core/src/tools/orchestrator.rs:182` 与 `core/src/tools/approvals.rs:320`；沙箱结果在 `orchestrator.rs:306/319/348/362/466/480/494`（每种升级/拒绝路径各打一次）。

---

## 3. Metrics 清单（含常量字符串，低基数 tag）

metric 名全部集中在 `otel/src/metrics/names.rs`，是"记录了哪些量化指标"的权威清单。摘录（值即上报的 metric name）：

```rust
// codex-rs/otel/src/metrics/names.rs
pub const TOOL_CALL_COUNT_METRIC: &str = "codex.tool.call";
pub const TOOL_CALL_DURATION_METRIC: &str = "codex.tool.call.duration_ms";
pub const API_CALL_COUNT_METRIC: &str = "codex.api_request";
pub const API_CALL_DURATION_METRIC: &str = "codex.api_request.duration_ms";
pub const SSE_EVENT_COUNT_METRIC: &str = "codex.sse_event";
pub const SSE_EVENT_DURATION_METRIC: &str = "codex.sse_event.duration_ms";
pub const TURN_E2E_DURATION_METRIC: &str = "codex.turn.e2e_duration_ms";
pub const TURN_TTFT_DURATION_METRIC: &str = "codex.turn.ttft.duration_ms";
pub const TURN_TTFM_DURATION_METRIC: &str = "codex.turn.ttfm.duration_ms";  // time-to-first-message
pub const TURN_TOOL_CALL_METRIC: &str = "codex.turn.tool.call";
pub const TURN_TOKEN_USAGE_METRIC: &str = "codex.turn.token_usage";
pub const GUARDIAN_REVIEW_COUNT_METRIC: &str = "codex.guardian.review";
pub const GUARDIAN_REVIEW_TOKEN_USAGE_METRIC: &str = "codex.guardian.review.token_usage";
pub const GOAL_CREATED_METRIC / GOAL_COMPLETED_METRIC / GOAL_BUDGET_LIMITED_METRIC / ...
pub const HOOK_RUN_METRIC / HOOK_RUN_DURATION_METRIC
pub const STARTUP_PHASE_DURATION_METRIC / STARTUP_PREWARM_DURATION_METRIC
pub const THREAD_STARTED_METRIC / THREAD_SKILLS_ENABLED_TOTAL_METRIC / ...
// 还有一整套 responses_api 引擎级细分：ttft/tbt × iapi/service（server 侧下发的 timing_metrics）
```

- counter/histogram/duration 三种：`SessionTelemetry::counter/histogram/record_duration`（`session_telemetry.rs:163/178/193`），失败只 `tracing::warn!` 不影响主流程。
- 每个 metric 会自动附加 `metadata_tag_refs()`（`session_telemetry.rs:380`）：`auth_mode / session_source / originator / service_name / model / app_version`（低基数，可安全做维度）。
- `Timer`（`otel/src/metrics/timer.rs`）用 RAII，`Drop` 时自动 `record_duration`——`TURN_E2E_DURATION_METRIC` 就是这么在 turn 结束自动落的（timer 创建于 `tasks/mod.rs:435`，存进 `RunningTask._timer`，任务结束 drop 时记录端到端耗时）。
- `responses_api` 引擎级 timing（`session_telemetry.rs:1151` `record_responses_websocket_timing_metrics`）解析**服务端在 WS 里回传的 `timing_metrics`**（`responses_duration_excl_engine_and_client_tool_time_ms`、`engine_service_total_ms`、`engine_iapi_ttft_total_ms` 等），把服务端推理耗时也纳入客户端指标——这是很深的端到端归因。

---

## 4. Run-level / Turn-level 完成判定

**没有"任务目标是否达成"的语义判定**。完成判定是纯生命周期信号：

### 4.1 Turn 完成事件
turn 结束由 `Session::on_task_finished()`（`core/src/tasks/mod.rs:563`）统一收口。它把 `SessionTaskResult` 分类：
```rust
// codex-rs/core/src/tasks/mod.rs:568
let (last_agent_message, abort_reason) = match task_result {
    Ok(last_agent_message) => (last_agent_message, None),
    Err(CodexErr::TurnAborted) => (None, Some(TurnAbortReason::Interrupted)),
    Err(err) => { warn!(%err, "..."); (None, None) }
};
```
然后发出终止事件（`tasks/mod.rs:754`）：中断则 `TurnAborted`，否则 `TurnComplete`。`TurnCompleteEvent`（`protocol/src/protocol.rs:1956`）字段就是"这一 turn 的成绩单"：
```rust
pub struct TurnCompleteEvent {
    pub turn_id: String,
    pub last_agent_message: Option<String>,  // 最后一条 assistant 消息
    pub error: Option<ErrorEvent>,           // 失败时的终止错误
    pub started_at / completed_at: Option<i64>,
    pub duration_ms: Option<i64>,
    pub time_to_first_token_ms: Option<i64>,
}
```
"成功 vs 失败"只体现在 `error` 是否为 `Some`（取自 `turn_context.terminal_error`）；**没有 pass/fail 打分、没有和期望输出对比**。这是"agent 会话完成"而非"评测通过"的判定。

### 4.2 turn 收尾时算出的统计（记录密度最高的地方）
`on_task_finished` 在发事件前，计算并上报本 turn 的全量指标（`tasks/mod.rs:625`）：
- `TURN_TOOL_CALL_METRIC`（本 turn 工具调用数，`tasks/mod.rs:656`）
- **turn 级 token 增量**：`turn_token_usage = 会话累计 - turn 开始时快照`（`tasks/mod.rs:661`），拆 input/cached_input/output/reasoning_output/total 五类，分别打进 `TURN_TOKEN_USAGE_METRIC`（按 `token_type` tag 区分，`:711`）并 record 到当前 span（`codex.turn.token_usage.*`，`:680`）
- 同时通过 analytics 通道发 `TurnTokenUsageFact`（`tasks/mod.rs:704`）
- turn 计时分解 `TurnProfile`（`track_turn_profile`，`tasks/mod.rs:750`）

### 4.3 Turn 计时分段（turn_timing.rs）
`TurnProfileState`（`core/src/turn_timing.rs:56`）把一个 turn 的耗时切成互斥阶段并累加：`before_first_sampling_ms / sampling_ms / between_sampling_overhead_ms / tool_blocking_ms / after_last_sampling_ms`，外加 `sampling_request_count / sampling_retry_count`。用 RAII guard（`begin_sampling()`/`begin_tool_blocking()`，`turn_timing.rs:121/134`）标记进出，`complete()` 时把 rounding 余数补进最后阶段（`:291`），保证分段和 == 总耗时。TTFT/TTFM 判定在 `record_turn_ttft`/`record_turn_ttfm`（`turn_timing.rs:310/319`），TTFT 只认第一个"有内容的" response item（`response_item_records_turn_ttft`，`turn_timing.rs:353`：空文本/纯 AgentMessage 不算）。

### 4.4 Goal（唯一接近"完成度"的东西）
`ext/goal` + metrics `codex.goal.created/resumed/completed/budget_limited/usage_limited/blocked`（`names.rs:35`）是最接近"任务达成判定"的机制，但它是**用户显式设定 goal + token/时间预算**的产品功能（有 `has_token_budget`、`cumulative_tokens_accounted`），不是自动评测。`ThreadGoalStatus` 由 `codex-state` 管理，analytics 侧 `CodexGoalEventParams`（`analytics/src/events.rs:826`）上报。

---

## 5. Analytics 通道：app-server 业务事件（评测原料的另一半）

`codex-rs/analytics` 是**独立于 OTel 的第二套遥测**，走 app-server，专门给产品分析用。架构是"fact 入队 → reducer 归并 → 批量 HTTP POST"：

- 入口 `AnalyticsEventsClient`（`analytics/src/client.rs:66`），一堆 `track_*` 方法把 `AnalyticsFact` 塞进 256 长度的 mpsc（`ANALYTICS_EVENTS_QUEUE_SIZE = 256`，`client.rs:54`），队列满则丢弃 + warn（`client.rs:143`）。
- 后台 task 用 `AnalyticsReducer`（`analytics/src/reducer.rs`）把 fact 归并成 `TrackEventRequest`，再 `send_track_events`。**归并是关键**：像 turn 事件要等 `TurnStarted`+`TurnCompleted`+若干 item 事件到齐才产出一条完整记录。
- **目的地**（`client.rs:81`）：release 下是 `AnalyticsEventsDestination::Http { url: "{base_url}/codex/analytics-events/events" }`；debug 下可用 `CODEX...CAPTURE_FILE` 环境变量把事件写本地文件、禁网络（`client.rs:87`）。
- **门控**：`send_track_events` 里 `if !auth.uses_codex_backend() { return; }`（`client.rs:567`）——只有登录 Codex/ChatGPT 后端才发；`analytics_enabled == Some(false)` 时整个 queue 都不建（`client.rs:200`）。
- 只 track 白名单请求/通知：`track_request` 只认 `TurnStart/TurnSteer`（`client.rs:273`）；`track_notification` 只认 `TurnStarted/TurnCompleted/TurnDiffUpdated/ItemStarted/ItemCompleted/ItemGuardianApprovalReview*`（`client.rs:538`）。

**Analytics 事件的字段比 OTel 更结构化、更"产品分析"**。核心是 `CodexTurnEventParams`（`analytics/src/events.rs:850`），一条就是一个 turn 的完整画像（这是全仓最"评测味"的结构）：
```rust
// codex-rs/analytics/src/events.rs:850  (节选)
pub struct CodexTurnEventParams {
    thread_id, session_id, turn_id, submission_type,
    model, model_provider, sandbox_policy, reasoning_effort, approval_policy,
    num_input_images, is_first_turn,
    status: Option<TurnStatus>,          // Completed / Errored / Interrupted
    turn_error: Option<CodexErrorInfo>, codex_error_kind, codex_error_http_status_code,
    steer_count,
    total_tool_call_count, shell_command_count, file_change_count,
    mcp_tool_call_count, dynamic_tool_call_count, subagent_tool_call_count,
    web_search_count, image_generation_count,       // ← 按工具类型分桶计数
    input_tokens, cached_input_tokens, output_tokens, reasoning_output_tokens, total_tokens,
    before_first_sampling_ms, sampling_ms, between_sampling_overhead_ms,
    tool_blocking_ms, after_last_sampling_ms,       // ← 和 TurnProfile 对齐
    sampling_request_count, sampling_retry_count,
    duration_ms, started_at, completed_at,
}
```
`TurnStatus`（`analytics/src/facts.rs:248`）= `Completed / Errored / Interrupted` —— 这才是 run-level 完成判定的枚举，但仍是"跑没跑完/报没报错"，不是"答对没答对"。

其它按工具类型专门建的事件（都继承 `CodexToolItemEventBase`，`events.rs:518`，含 `terminal_status: Completed/Failed/Rejected/Interrupted`、`failure_kind`、`final_approval_outcome`、`review_count/guardian_review_count/user_review_count`）：
- `CodexCommandExecutionEventParams`（`events.rs:634`）：`exit_code`、命令动作分类计数（read/list/search/unknown）
- `CodexFileChangeEventParams`（`events.rs:653`）：add/update/delete/move 计数
- `CodexMcpToolCallEventParams`（`events.rs:670`）：mcp_server/tool 名、`mcp_error_present`
- `CodexCompactionEventParams`（`events.rs:792`）：压缩前后 token、summary token、trigger/reason/strategy/status
- `GuardianReviewEventParams`（`events.rs:264`）：审批 LLM 的决策、TTFT、token、超时、失败原因——极其详细
- `CodexAcceptedLineFingerprintsEvent`（`events.rs:100`）：**被用户接受的代码行的指纹**（`accepted_added_lines`/`accepted_deleted_lines` + `line_fingerprints`）——这是最接近"效果度量"的信号（衡量模型产出被采纳了多少），但仍是产品指标不是 eval。

---

## 6. Rollout JSONL：持久化即记录（什么写盘）

`RolloutRecorder`（`rollout/src/recorder.rs:84`）把会话写成 `~/.codex/sessions/rollout-<ts>-<uuid>.jsonl`（`recorder.rs:74` 注释给了 `jq`/`fx` 查看示例）。**"哪些东西写盘"由 policy 决定**（`rollout/src/policy.rs`）：
- `should_persist_response_item`（`policy.rs:38`）：Message/Reasoning/各类 ToolCall/Compaction 等持久化；`AdditionalTools`/`CompactionTrigger`/`Other` 不持久化。
- `should_persist_event_msg`（`policy.rs:86`）：**只持久化少数生命周期/耗时事件**——`TokenCount`、`TurnStarted`、`TurnComplete`、`TurnAborted`、`ThreadGoalUpdated`、`ItemCompleted`（Paginated 模式）等为 true；而 `Error`、`ExecCommandEnd`、`GuardianAssessment` 等**大量瞬态事件明确不写盘**（`policy.rs:118`，注释 "Transient, non-durable events"）。

所以 rollout 文件是"可重建对话历史 + 关键 turn 计时/token 里程碑"的最小集合，**不是完整的遥测日志**。turn 结束会 `flush_rollout()`（`tasks/mod.rs:806`）确保终止事件落盘。`TurnStartedEvent` 里还存了 `trace_id`（`protocol.rs:1985` 附近注释："Persist for rollout consumers that correlate turns with telemetry traces"）——**故意把 rollout 和 OTel trace 关联起来**。

---

## 7. Rollout-trace：opt-in 本地深度诊断（"observe first, interpret later"）

`codex-rs/rollout-trace` 是**独立于以上所有的调试通道**，只有设了 `CODEX_ROLLOUT_TRACE_ROOT`（常量在 `rollout-trace/src/thread.rs:44`）才启用，README 头明确声明：**不上传、不遥测，纯本地**，且因含 prompt/响应/工具输入输出/终端输出/路径而"敏感"。

设计哲学（README）：热路径**只写原始有序事件 + payload 引用**（`trace.jsonl` + `payloads/*.json` + `manifest.json`），不在运行时构图；离线用 reducer `replay_bundle`（`rollout-trace/src/lib.rs:58`）回放成语义图 `state.json`。命令行：`codex debug trace-reduce <bundle>`。它能回答"哪个模型请求产生了这个工具调用""哪个 code-mode exec cell 发起了嵌套工具调用""multi-agent v2 里哪个 tool call spawn 了子线程"这类因果问题。子 agent 共享同一个 root writer，所以整棵 rollout 树在一个 bundle 里（含 `interaction_edges` 记录 spawn/task/result/close 信息流）。

这是"trace"能力里最完整的一块，但**用途是人工调试，不是自动评测**。

---

## 8. Harness-level 评测：基本没有（重要发现）

对着问题"有没有 harness-level 的评测（benchmark/eval 套件）"逐一核查，结论是**几乎没有**：

- 全仓 grep `swe.?bench|eval.?suite|benchmark.?suite|scoring|task.?success|pass@|accuracy`（排除 tests/docs），命中的全是无关文件（review rubric、doctor 输出、network config 等），**没有任何评测/打分套件**。
- 整个 Cargo workspace `criterion`/`[[bench]]` 搜索 → **零命中**。
- 唯一的"benchmark"是 `codex-rs/cli/e2e_benches/codex_help.rs`：一个 `divan` 微基准，`sample_count=20`，只做 `codex --help` 并断言退出成功，注释自己说是"cheap, deterministic Codex invocation … 更丰富的场景可以另加 benchmark binary"——即**只测 CLI 启动延迟，不测 agent 能力**。
```rust
// codex-rs/cli/e2e_benches/codex_help.rs
#[divan::bench(sample_count = 20, sample_size = 1)]
fn codex_help(bencher: Bencher) {
    let codex = codex_utils_cargo_bin::cargo_bin("codex")...;
    bencher.bench_local(move || {
        let output = Command::new(&codex).arg("--help").output()...;
        assert!(output.status.success(), "codex --help should succeed");
    });
}
```
- `codex review` 模式（`prompts/templates/review/rubric.md`）是让**模型按 rubric 审别人代码**的产品功能，不是评 Codex 自己。
- 唯一带"通过/失败对比"味道的是各 crate 的单元/集成测试（`*_tests.rs`、`tests/suite/`），比如 `otel/tests/suite/` 里有 snapshot/timing/routing policy 测试——那是**软件测试**，不是 agent 评测。

**含义**：OpenAI 的 SWE-bench / agent 能力评测显然是在这个开源仓库**之外**（内部 eval 基础设施）跑的。这个仓库的定位是"生产客户端 + 把生产遥测发回后端"，评测闭环不在仓库内。

---

## 9. 数据如何回流去改进 harness

把上面串起来，回流路径是**"生产遥测 → OpenAI 后端 → 人工/离线分析"**，仓库内没有自改进代码：

1. **Metrics/Logs/Traces → Statsig / OTLP**（§1）：release 下 metrics 默认发 `https://ab.chatgpt.com/otlp/v1/metrics`（Statsig，OpenAI 的实验/指标平台）。这天然支撑 A/B 实验和聚合监控。
2. **Analytics 业务事件 → `/codex/analytics-events/events`**（§5）：结构化 per-turn/per-tool 画像，含 token、耗时分段、工具分桶、错误码、审批结果、**被接受代码行指纹**。这些是产品团队评估"harness 改动有没有让 turn 更快/更省 token/工具成功率更高/产出更常被采纳"的原料。
3. **span_attributes / tracestate 可配置**（`config.rs:38`、README）：允许把 Codex trace 挂到调用方（IDE/云）的分布式 trace 上，做端到端归因。
4. **rollout JSONL / rollout-trace 本地**：给开发者/support 复现 & 调试单个会话，间接反哺 harness 改进。

但要强调：**这些是"数据外发 + 人来改"，不是仓库内闭环**。没有代码消费遥测去自动调 prompt/参数；`Feature::` 开关、`models.json` 服务端下发（见 recon §6）才是"改 harness"的实际抓手，而它们的 rollout 决策发生在后端/人手里。

---

## 10. 关键文件:行号 速查

- OTel 事件宏 & 隐私分流：`otel/src/events/shared.rs:4/24/42`、`otel/src/targets.rs:1`
- SessionTelemetry 全部事件：`otel/src/events/session_telemetry.rs:106`（`user_prompt:949`、`tool_result_with_tags:1102`、`record_api_request:542`、`sandbox_outcome:1009`、`tool_decision:992`）
- Metric 名清单：`otel/src/metrics/names.rs:1`
- provider/exporter/filter：`otel/src/provider.rs:77/156/167/184`
- exporter 配置 & Statsig & debug 降级：`otel/src/config.rs:9/13/50`
- core 侧装配 + analytics 门控：`core/src/otel_init.rs:16/70`
- OtelConfig 默认值：`config/src/types.rs:47/579`
- turn 完成收口 + turn 级 token/工具指标：`core/src/tasks/mod.rs:563/625/656/661/711/754`
- TurnComplete 协议类型：`protocol/src/protocol.rs:1956`
- turn 计时分段：`core/src/turn_timing.rs:56/121/291/353`
- rollout 持久化 policy（什么写盘）：`rollout/src/policy.rs:38/86/118`
- rollout 落盘路径/格式：`rollout/src/recorder.rs:74/84`
- Analytics client/队列/目的地/门控：`analytics/src/client.rs:54/81/200/273/538/567`
- Analytics 事件结构（turn 画像）：`analytics/src/events.rs:850`（工具事件基类 `:518`，接受行指纹 `:100`）
- Rollout-trace（opt-in 诊断）：`rollout-trace/README.md`、`rollout-trace/src/lib.rs:58`、`rollout-trace/src/thread.rs:44`
- 唯一 benchmark（只测启动）：`cli/e2e_benches/codex_help.rs`
