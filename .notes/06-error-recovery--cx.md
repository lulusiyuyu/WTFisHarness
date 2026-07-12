# Codex（OpenAI, Rust）—— Error & Recovery 专题笔记

> 仓库根：`/home/lsy/project_set/playground/WTFisHarness/codex-src`
> 本文所有 `文件:行号` 均以该根为基准（绝对路径 = 根 + 路径）。
> 核心结论先行：Codex 的错误处理是**分层的**——(1) 传输层重试（HTTP/SSE/WS，`codex-client` + `codex-api`）；(2) turn 级流重试（`session/turn.rs` + `responses_retry.rs`）；(3) 工具级"错误当成一条 function_call_output 喂回模型"（`FunctionCallError::RespondToModel`）；(4) 中断/放弃（`Op::Interrupt` → `abort_all_tasks`）。**没有**"最大 turn 数 / 迭代上限"这种前进保证，靠的是压缩（compaction）把上下文压下去避免死循环。

---

## 1. 错误类型总览：`CodexErr` 与 `is_retryable()`

核心错误枚举在 `codex-rs/protocol/src/error.rs:68` `pub enum CodexErr`。关键变体（原文措辞很重要，模型/用户看到的就是这些字符串）：

```rust
// codex-rs/protocol/src/error.rs:68
pub enum CodexErr {
    #[error("turn aborted. Something went wrong? Hit `/feedback` to report the issue.")]
    TurnAborted,
    #[error("stream disconnected before completion: {0}")]
    Stream(String, Option<Duration>),          // 可选的"建议重试延迟"
    #[error("Codex ran out of room in the model's context window. Start a new thread or clear earlier history before retrying.")]
    ContextWindowExceeded,
    #[error("timeout waiting for child process to exit")]
    Timeout,                                    // run_command_stream 子进程超时
    #[error("request timed out")]
    RequestTimeout,
    #[error("interrupted (Ctrl-C). Something went wrong? Hit `/feedback` to report the issue.")]
    Interrupted,                                // 用户按了 Ctrl-C（SIGINT）
    #[error("Selected model is at capacity. Please try a different model.")]
    ServerOverloaded,
    #[error("We're currently experiencing high demand, which may cause temporary errors.")]
    InternalServerError,
    #[error("internal error; agent loop died unexpectedly")]
    InternalAgentDied,
    // ... UsageLimitReached / QuotaExceeded / UsageNotIncluded / RetryLimit / CyberPolicy ...
}
```

**是否重试**由 `CodexErr::is_retryable()` 一张白名单决定，`codex-rs/protocol/src/error.rs:176`：

- **可重试**（`true`）：`Stream(..)`、`Timeout`、`RequestTimeout`、`UnexpectedStatus(_)`、`ResponseStreamFailed(_)`、`ConnectionFailed(_)`、`InternalServerError`、`InternalAgentDied`、`Io(_)`、`Json(_)`、`TokioJoin(_)`。
- **不可重试**（`false`）：`TurnAborted`、`Interrupted`、`ContextWindowExceeded`、`UsageLimitReached(_)`、`ServerOverloaded`、`QuotaExceeded`、`UsageNotIncluded`、`CyberPolicy`、`InvalidRequest(_)`、`Sandbox(_)`、`RetryLimit(_)`、`RefreshTokenFailed(_)` 等。
  - 注意：`ServerOverloaded`、`UsageLimitReached`、`RetryLimit` 都是**不可重试**——因为它们已经是"重试到头/服务端明确拒绝"的终态，不该再本地打转。

`CodexErr` 还负责翻译成**面向客户端的协议错误** `to_codex_protocol_error()`（`error.rs:224`）和**面向 UI 的字符串** `to_error_event()`（`error.rs:254`）。UI 字符串有 2KB 上限：`ERROR_MESSAGE_UI_MAX_BYTES = 2*1024`（`error.rs:30`），`get_error_message_ui()`（`error.rs:608`）做截断。

`CancelErr`（取消令牌触发）统一转成 `TurnAborted`：`error.rs:169` `impl From<CancelErr> for CodexErr`。

---

## 2. 重试与退避（Backoff）—— 两套 backoff 实现

### 2.1 传输层（unary HTTP，`codex-client`）

`codex-rs/codex-client/src/retry.rs`。`RetryPolicy { max_attempts, base_delay, retry_on }`，`RetryOn { retry_429, retry_5xx, retry_transport }`。判定：

```rust
// codex-rs/codex-client/src/retry.rs:22
impl RetryOn {
    pub fn should_retry(&self, err: &TransportError, attempt: u64, max_attempts: u64) -> bool {
        if attempt >= max_attempts { return false; }
        match err {
            TransportError::Http { status, .. } =>
                (self.retry_429 && status.as_u16() == 429)
                || (self.retry_5xx && status.is_server_error()),
            TransportError::Timeout | TransportError::Network(_) => self.retry_transport,
            _ => false,
        }
    }
}
// backoff：指数退避 + jitter（codex-client/src/retry.rs:38）
pub fn backoff(base: Duration, attempt: u64) -> Duration {
    if attempt == 0 { return base; }
    let exp = 2u64.saturating_pow(attempt as u32 - 1);   // 2^(attempt-1)
    let millis = base.as_millis() as u64;
    let raw = millis.saturating_mul(exp);
    let jitter: f64 = rand::rng().random_range(0.9..1.1); // ±10% 抖动
    Duration::from_millis((raw as f64 * jitter) as u64)
}
// run_with_retry 循环 for attempt in 0..=max_attempts，失败 sleep(backoff(base, attempt+1))
```

Responses 请求的 `RetryConfig` 由 provider 组装（`codex-rs/model-provider-info/src/lib.rs:262`）：

```rust
let retry = ApiRetryConfig {
    max_attempts: self.request_max_retries(),  // 默认 4
    base_delay: Duration::from_millis(200),
    retry_429: false,                            // ★ 429 不在传输层重试
    retry_5xx: true,
    retry_transport: true,
};
```

`retry_429 = false` 很关键：429（限流）**不在传输层盲重**，而是被 `map_api_error` 翻成 `UsageLimitReached`/`RetryLimit` 等语义化错误后走上层逻辑（见 §3）。

### 2.2 turn 级流重试（SSE/WS 断流后重连整个采样请求）

`codex-rs/core/src/util.rs:85` 是第二套 backoff（turn 级用它）：

```rust
// codex-rs/core/src/util.rs:8
const INITIAL_DELAY_MS: u64 = 200;
const BACKOFF_FACTOR: f64 = 2.0;
// codex-rs/core/src/util.rs:85
pub fn backoff(attempt: u64) -> Duration {
    let exp = BACKOFF_FACTOR.powi(attempt.saturating_sub(1) as i32);
    let base = (INITIAL_DELAY_MS as f64 * exp) as u64;      // 200ms * 2^(attempt-1)
    let jitter = rand::rng().random_range(0.9..1.1);         // ±10%
    Duration::from_millis((base as f64 * jitter) as u64)
}
```

重连决策集中在 `codex-rs/core/src/responses_retry.rs:22` `handle_retryable_response_stream_error()`：

```rust
// 1) 已达上限但可切换传输（WS→HTTPS fallback）：重置 retries=0，发 Warning 事件，继续
if *retries >= max_retries && client_session.try_switch_fallback_transport(...) {
    sess.send_event(EventMsg::Warning(WarningEvent {
        message: format!("Falling back from WebSockets to HTTPS transport. {err:#}"),
    })).await;
    *retries = 0;
    return Ok(());
}
// 2) 还没到上限：retries+=1，算 delay，睡眠后重试
if *retries < max_retries {
    *retries += 1;
    let delay = match &err {
        CodexErr::Stream(_, requested_delay) => requested_delay.unwrap_or_else(|| backoff(retry_count)),
        _ => backoff(retry_count),          // ★ 服务端可通过 Stream(_, Some(delay)) 指定退避
    };
    // release 构建下，首次 WS 重连不弹提示（降噪）；否则调 notify_stream_error
    sess.notify_stream_error(turn_context, format!("Reconnecting... {retry_count}/{max_retries}"), err).await;
    tokio::time::sleep(delay).await;
    return Ok(());
}
Err(err)  // 3) 到顶：把错误抛出去
```

调用点在采样重试循环 `codex-rs/core/src/session/turn.rs:1144` `run_sampling_request()` 的 `loop {}`：`try_run_sampling_request` 返回错误后，先分流不可重试的终态（`ContextWindowExceeded` 直接返回并 `set_total_tokens_full`；`UsageLimitReached` 更新限流快照后返回），再 `if !err.is_retryable() { return Err(err); }`，否则调 `handle_retryable_response_stream_error(...)` 并 `record_sampling_retry()` 累计埋点（`turn.rs:1197`）。

### 2.3 重试次数常量与上限（`codex-rs/model-provider-info/src/lib.rs`）

```rust
// codex-rs/model-provider-info/src/lib.rs:26-33
const DEFAULT_STREAM_IDLE_TIMEOUT_MS: u64 = 300_000;   // 5 分钟 SSE 空闲超时
const DEFAULT_STREAM_MAX_RETRIES: u64 = 5;             // turn 级流重连次数
const DEFAULT_REQUEST_MAX_RETRIES: u64 = 4;            // 传输层 unary 重试次数
pub const DEFAULT_WEBSOCKET_CONNECT_TIMEOUT_MS: u64 = 15_000;
const MAX_STREAM_MAX_RETRIES: u64 = 100;               // 用户可配上限（硬顶）
const MAX_REQUEST_MAX_RETRIES: u64 = 100;
```

访问器 `stream_max_retries()` / `request_max_retries()`（`lib.rs:302/309`）用 `.unwrap_or(default).min(MAX_*)` —— 用户可通过 config 覆盖但被硬顶到 100。`stream_idle_timeout()`（`lib.rs:316`）默认 5 分钟。

---

## 3. API 报错怎么分类：`map_api_error`（`codex-rs/codex-api/src/api_bridge.rs:18`）

这是把底层 `ApiError`/`TransportError` 翻成语义化 `CodexErr` 的**中枢**：

```rust
// codex-rs/codex-api/src/api_bridge.rs:18
pub fn map_api_error(err: ApiError) -> CodexErr {
    match err {
        ApiError::ContextWindowExceeded => CodexErr::ContextWindowExceeded,
        ApiError::QuotaExceeded         => CodexErr::QuotaExceeded,
        ApiError::UsageNotIncluded      => CodexErr::UsageNotIncluded,
        ApiError::Retryable { message, delay } => CodexErr::Stream(message, delay), // 带建议延迟
        ApiError::Stream(msg)           => CodexErr::Stream(msg, None),
        ApiError::ServerOverloaded      => CodexErr::ServerOverloaded,
        ApiError::Transport(TransportError::Http { status, headers, body, url }) => {
            // 503 且 body.error.code ∈ {server_is_overloaded, slow_down} → ServerOverloaded
            // 400 且 code == "cyber_policy"            → CyberPolicy{message}
            // 400 且 body 含 "does not represent a valid image" → InvalidImageRequest()
            // 400 其它                                 → InvalidRequest(body)
            // 500                                      → InternalServerError
            // 429 且 error_type=="usage_limit_reached" → UsageLimitReached{plan,resets_at,rate_limits,...}
            // 429 且 error_type=="usage_not_included"  → UsageNotIncluded
            // 429 其它                                 → RetryLimit{status, request_id}
            // 其它状态                                 → UnexpectedStatus{...cf_ray, request_id, auth_error...}
        }
        TransportError::RetryLimit => CodexErr::RetryLimit(...500...),
        TransportError::Timeout    => CodexErr::RequestTimeout,
        TransportError::Network(msg) | TransportError::Build(msg) => CodexErr::Stream(msg, None),
    }
}
```

要点：
- **限流（429）细分**：`usage_limit_reached` 会解析 `resets_at`、rate-limit 快照、plan 类型、promo 文案，最终 `UsageLimitReachedError::Display`（`error.rs:432`）生成一大段面向用户的话术（不同 plan 不同引导链接，如 "You've hit your usage limit. Upgrade to Pro ..."，见 `error.rs:489-524`）。
- **SSE 流内的 `response.failed` 事件**在 `codex-rs/codex-api/src/sse/responses.rs:387` 单独分类：`context_length_exceeded`→ContextWindowExceeded；`insufficient_quota`→QuotaExceeded；`cyber_policy`→CyberPolicy；`invalid_prompt`/`bio_policy`→InvalidRequest；`server_is_overloaded`/`slow_down`→ServerOverloaded；其余 → `ApiError::Retryable { message, delay }`，其中 delay 来自 `try_parse_retry_after`。
- **Retry-After 解析**：`sse/responses.rs:598` `try_parse_retry_after()`，仅当 `code=="rate_limit_exceeded"`，用正则 `(?i)try again in\s*(\d+(?:\.\d+)?)\s*(s|ms|seconds?)`（`sse/responses.rs:659`）从错误文案里抠出秒/毫秒，塞进 `CodexErr::Stream(_, Some(delay))`，从而覆盖默认 backoff。

**401（未授权）单独走 token 刷新重试**，不是普通 backoff：`codex-rs/core/src/client.rs:1472` 在 `stream_responses_api` 里遇到 `StatusCode::UNAUTHORIZED` 调 `handle_unauthorized(...)`（`client.rs:2093`）尝试刷新 ChatGPT token 一次，用 `PendingUnauthorizedRetry` 记录状态后 `continue` 重发；刷新失败则 `RefreshTokenFailed`（不可重试）。WS 路径同理见 `client.rs:1603`。

---

## 4. 工具失败 / 超时 / 非法输出 —— "错误当成一条 output 喂回模型"

这是 Codex 最核心的容错哲学：**工具出错不崩，绝大多数情况把错误文本原样打包成 `function_call_output` 交回模型让它自我纠正**。

### 4.1 `FunctionCallError`：只有两档

```rust
// codex-rs/tools/src/function_call_error.rs:4
pub enum FunctionCallError {
    #[error("{0}")]
    RespondToModel(String),     // ★ 绝大多数：错误文本回给模型，turn 继续
    #[error("Fatal error: {0}")]
    Fatal(String),              // 极少数：升级成 CodexErr::Fatal，turn 挂掉
}
```

全 core 里 `RespondToModel` 用了 200+ 处（`grep` 计数 211）。典型措辞（原文）：
- 参数解析失败：`"failed to parse function arguments: {err}"`（`core/src/tools/handlers/mod.rs:88`）。
- 未知工具：`"unsupported call: {tool_name}"` / `"unsupported custom tool call: {tool_name}"`（`core/src/tools/registry.rs:733`，由 `registry.rs:457` 包成 `RespondToModel`）。
- apply_patch：`"failed to parse apply_patch: {err}"`（`handlers/apply_patch.rs:131`）、`"apply_patch verification failed: {parse_error}"`（`apply_patch.rs:367/477`）。
- tool_search 参数：`"failed to parse tool_search arguments: {err}"`（`core/src/tools/router.rs:137`）。

`Fatal` 只在真正内部不一致时用，例如：`"tool produced no output"`（`registry.rs:636`）、`"tool {name} invoked with incompatible payload"`（`registry.rs:476/488`）、`"tool task failed to receive: {err:?}"`（tokio join 失败，`parallel.rs:206`）。`Fatal` 最终在 `parallel.rs:86` 被转成 `CodexErr::Fatal(message)` 让整个 turn 失败。

### 4.2 从 `FunctionCallError` 到模型可见的 output

`codex-rs/core/src/tools/parallel.rs:83` `handle_tool_call`：

```rust
match future.await {
    Ok(response) => Ok(response.into_response()),
    Err(FunctionCallError::Fatal(message)) => Err(CodexErr::Fatal(message)),   // 唯一致命出口
    Err(other) => Ok(Self::failure_response(error_call, other)),               // 其余都变 output
}
```

`failure_response`（`parallel.rs:210`）把错误文本塞进 `FunctionCallOutputPayload { body: Text(message), success: Some(false) }`（Custom 工具走 `CustomToolCallOutput`）。`success: false` 是给模型的信号。

### 4.3 exec/shell 失败 & 超时的措辞（`core/src/tools/events.rs:357` `finish()`）

exec 类工具的结果格式化最能体现"喂回措辞"：

```rust
// codex-rs/core/src/tools/events.rs:363
Ok(output) => {
    let content = format_exec_output_for_model(&output);  // 含 Exit code / Wall time / Output
    if exit_code == 0 { Ok(content) }
    else { Err(FunctionCallError::RespondToModel(content)) }  // 非零退出码 = 失败，但仍喂回全文
}
Err(ToolError::Codex(CodexErr::Sandbox(SandboxErr::Timeout { output }))) => {
    let response = format_exec_output_for_model(&output);
    Err(FunctionCallError::RespondToModel(response))
}
Err(ToolError::Codex(CodexErr::Sandbox(SandboxErr::Denied { output, .. }))) => { /* 同上，喂回 output */ }
Err(ToolError::Codex(err)) => {
    let message = format!("execution error: {err:?}");
    Err(FunctionCallError::RespondToModel(message))
}
Err(ToolError::Rejected(msg)) => { /* "exec command rejected by user" / "patch rejected by user" */ }
```

**超时文本**（模型看到的）在 `core/src/tools/mod.rs:120` `build_content_with_timeout()`：

```rust
if exec_output.timed_out {
    format!("command timed out after {} milliseconds\n{}",
            exec_output.duration.as_millis(), exec_output.aggregated_output.text)
}
```

而 `format_exec_output_for_model`（`mod.rs:82`）前缀 `Exit code: {n}` / `Wall time: {s} seconds`，超限时加 `Total output lines: {n}`，正文用 `truncate_text` 按模型 `truncation_policy` 截断。UI 侧的超时话术在 `error.rs:629`：`"error: command timed out after {ms} ms"`。

### 4.4 exec 超时/取消的底层机制（`core/src/exec.rs`）

```rust
// codex-rs/core/src/exec.rs:58-89
pub const DEFAULT_EXEC_COMMAND_TIMEOUT_MS: u64 = 10_000;    // ★ shell 默认 10s 超时
const TIMEOUT_CODE: i32 = 64;                               // 合成信号号
const EXEC_TIMEOUT_EXIT_CODE: i32 = 124;                    // 约定的 timeout 退出码
const CANCELLATION_TERMINATION_GRACE_PERIOD: Duration = Duration::from_millis(50); // TERM→KILL 宽限
pub const IO_DRAIN_TIMEOUT_MS: u64 = 2_000;                 // ★ 防"孙进程继承 fd 导致 read() 永久阻塞"
```

`exec.rs:1004` 的 `tokio::select!`：子进程正常退出 / 超时（`kill_child_process_group` + 合成 `128+TIMEOUT_CODE`，标记 `timed_out=true`）/ 取消（先 `terminate_process_group` 发 TERM，`CANCELLATION_TERMINATION_GRACE_PERIOD=50ms` 宽限后 `kill`）/ 进程内 `tokio::signal::ctrl_c()`（`exec.rs:1054`，立即 kill + 合成 `128+SIGKILL`）。

`IO_DRAIN_TIMEOUT_MS=2000` 是**明确的"防卡死"设计**（`exec.rs:82-89` 注释）：kill 掉直接子进程后，若孙进程还占着 stdout/stderr 管道，`read_capped` 会永久阻塞把整个 agent 挂死；所以对 IO 收集任务加 2s 硬超时，超时就 `handle.abort()`。输出还有内存上限 `EXEC_OUTPUT_MAX_BYTES`（= `DEFAULT_OUTPUT_BYTES_CAP`）和事件上限 `MAX_EXEC_OUTPUT_DELTAS_PER_CALL = 10_000`（`exec.rs:80`），防单条命令 OOM/刷屏。

### 4.5 沙箱拒绝的"升级重试"（`core/src/tools/orchestrator.rs:137`）

沙箱内命令失败（`SandboxErr::Denied`）会走一条**升级重试**路径：`ToolOrchestrator::run` 首次在沙箱里跑，被拒后若 `tool.escalate_on_failure()` 且策略允许，则请求审批"retry without sandbox?"，批准后**脱离沙箱重试一次**。审批文案：`"command failed; retry without sandbox?"`（`orchestrator.rs:517` `build_denial_reason_from_output`，注释说保持"terse and stable"给测试用）；网络类拒绝则 `format!("Network access to \"{host}\" is blocked by policy.")`（`orchestrator.rs:376`）。是否"像沙箱拒绝"用关键词启发式判定：`sandboxing/src/denial.rs:14` 的 7 个关键词（`operation not permitted` / `permission denied` / `read-only file system` / `seccomp` / `sandbox` / `landlock` / `failed to write file`）+ Linux SIGSYS（`128+SIGSYS`）。

---

## 5. 模型输出非法（malformed / 缺 output）如何处理

### 5.1 参数非法

`serde_json` 解析失败统一走 `parse_arguments`（`handlers/mod.rs:84`）→ `RespondToModel("failed to parse function arguments: {err}")`，turn 不中断，模型下一步能看到解析错误自我修正。

### 5.2 缺失的 tool 输出（模型只发了 call，没配对 output）—— 上下文自愈

历史规范化 `codex-rs/core/src/context_manager/normalize.rs`：

- `ensure_call_outputs_present()`（`normalize.rs:18`）：扫描历史，凡是有 `FunctionCall` 但没有对应 `FunctionCallOutput` 的，**合成一条 `output = "aborted"` 插到 call 后面**（`normalize.rs:53-59`）。ToolSearch/CustomTool/LocalShell 同理。合成 output 的 id 用固定命名空间 UUID v5 派生（`SYNTHETIC_OUTPUT_ID_NAMESPACE`，`normalize.rs:16`），保证跨 retry/resume 稳定不破坏 prompt 缓存。
- `remove_orphan_outputs()`（`normalize.rs:145`）：反向清理——有 output 但找不到对应 call 的孤儿 output 被 `retain` 掉，并 `error_or_panic("Orphan function call output for call id: {call_id}")`。

`error_or_panic`（`util.rs:92`）：**debug 构建下直接 `panic!`，release 下只 `error!` 日志** —— 说明这些是"不该发生但要防御"的不变量。`history.rs:364` 在构建 prompt 前会调 `remove_orphan_outputs`。

### 5.3 非法图片（image poisoning）—— turn 内自愈重试

`core/src/session/turn.rs:420` 对 `CodexErr::InvalidImageRequest()` 特殊处理：锁住 state，`error_or_panic("Invalid image detected; sanitizing tool output to prevent poisoning")`，调 `history.replace_last_turn_images("Invalid image")` 把图片替换成占位符后 `continue`（turn 内重试）；替换不了才发 Error 事件 `"Invalid image in your last message. Please remove it and try again."` 并 break。占位符文本见 `normalize.rs:13` `"image content omitted because you do not support image input"`。

---

## 6. 卡死 / 空转检测（前进保证）—— **基本没有硬性上限，靠压缩兜底**

这是一个**重要的"没做/做得很轻"发现**：

1. **没有 max_turns / max_iterations / 迭代上限**。`grep -rn "max_turns|max_iterations|MAX_STEPS|iteration_limit"` 全仓无命中。turn 主循环 `core/src/session/turn.rs:226` `loop {}` 只要 `needs_follow_up`（模型还要继续，或有 pending 输入）就一直转，退出条件是 `!needs_follow_up`（`turn.rs:372`）或错误 break。
2. **唯一的"防无限循环"是自动压缩**。`turn.rs:346` 有一句直白的注释：
   ```rust
   // as long as compaction works well in getting us way below the token limit,
   // we shouldn't worry about being in an infinite loop.
   if needs_follow_up && (sess.take_new_context_window_request().await || token_limit_reached) {
       run_auto_compact(...).await   // 触发压缩，压完 continue
   }
   ```
   即：设计者明确承认"没有循环计数器"，赌的是"上下文写满 → 触发 compaction → token 掉下来 → 不会真死循环"。如果压缩本身反复失败，会走错误分支 break，而不是无限转。
3. **SSE 空闲超时是唯一的"流层卡死"看门狗**：`sse/responses.rs:494` `process_sse_with_treatment` 的 `timeout(idle_timeout, stream.next())`，超时发 `ApiError::Stream("idle timeout waiting for SSE")`（`sse/responses.rs:520`）——默认 5 分钟（`DEFAULT_STREAM_IDLE_TIMEOUT_MS=300_000`）。流关闭但没 `response.completed` 则 `"stream closed before response.completed"`（`sse/responses.rs:515` / `turn.rs:2032`）。这类都是可重试 `Stream`。
4. **Guardian 审批熔断器**（自动审批模式下的"防打转"）：`core/src/guardian/mod.rs:78` `GuardianRejectionCircuitBreaker`。同一 turn 内自动审批连续拒绝 `MAX_CONSECUTIVE_GUARDIAN_DENIALS_PER_TURN = 3` 次，或最近 50 次窗口内累计拒绝 `MAX_RECENT_AUTO_REVIEW_DENIALS_PER_TURN = 10` 次（`mod.rs:49-51`），就触发 `InterruptTurn`，发文案 `"Automatic approval review rejected too many approval requests for this turn (... consecutive, ... in the last 50 reviews); interrupting the turn."`（`guardian/review.rs:247`）并中断该 turn —— 防止"模型反复请求被反复拒绝"的活锁。这算是唯一一处针对"重复失败"的显式前进保证。

小结：**Codex 对"agent 空转/来回打转"几乎不设硬护栏**（不像有的框架有 max_iterations），它的前进保证来自：token 预算 + 自动压缩（避免上下文层面死循环）+ SSE 空闲超时（避免网络层挂死）+ Guardian 熔断（避免审批活锁）。业务层面"模型自己陷入反复无效工具调用"是**不被检测**的。

---

## 7. 中断（Ctrl-C / ESC）如何处理

### 7.1 协议入口：`Op::Interrupt` → `interrupt_task` → `abort_all_tasks`

提交循环 `core/src/session/handlers.rs:726`：`Op::Interrupt => { interrupt(&sess).await; }`。`interrupt`（`handlers.rs:63`）→ `sess.interrupt_task()` → `abort_all_tasks(TurnAbortReason::Interrupted)`（`tasks/mod.rs:492`）。

`abort_all_tasks` / `abort_turn_if_active`（`tasks/mod.rs:522`）取出活跃 turn，调 `handle_task_abort`，随后 `input_queue.clear_pending`，若是 `Interrupted` 还会 `maybe_start_turn_for_pending_work()`（把用户中断时排队的输入接着跑）。

另有全局中断清理（`handlers.rs:604` `abort_all_tasks` 之外的 shutdown 路径）：`unified_exec_manager.terminate_all_processes()`、`code_mode_service.shutdown()`、`mcp manager.shutdown()`、`guardian_review_session.shutdown()`。

### 7.2 优雅中断的时序：`handle_task_abort`（`tasks/mod.rs:834`）

```rust
task.cancellation_token.cancel();                // 1) 先发取消令牌（协作式）
select! {
    _ = task.done.notified() => {},              // 2a) 任务自己收尾
    _ = sleep(GRACEFULL_INTERRUPTION_TIMEOUT_MS) => {  // 2b) 100ms 没收尾就警告
        warn!("task {sub_id} didn't complete gracefully after 100ms");
    }
}
task.handle.abort();                             // 3) 硬 abort tokio 任务
session_task.abort(session_ctx, turn_context).await;  // 4) task 特定清理
// 5) 若是 Interrupted，往历史里写一条 "turn_aborted" 标记（见下）
// 6) flush_rollout 保证标记落盘后，再发 EventMsg::TurnAborted
```

`GRACEFULL_INTERRUPTION_TIMEOUT_MS = 100`（`tasks/mod.rs:67`）—— 中断后只给 100ms 优雅收尾，之后硬砍。

### 7.3 中断喂给模型的措辞（`core/src/context/turn_aborted.rs`）

中断后往历史注入一条 `<turn_aborted>...</turn_aborted>` 标记，让下一 turn 模型知道"上次被人为打断"：

```rust
// codex-rs/core/src/context/turn_aborted.rs:9
const INTERRUPTED_GUIDANCE: &str = "The user interrupted the previous turn on purpose. Any running unified exec processes may still be running in the background. If any tools/commands were aborted, they may have partially executed.";
const INTERRUPTED_DEVELOPER_GUIDANCE: &str = "The previous turn was interrupted on purpose. Any running unified exec processes may still be running in the background. If any tools/commands were aborted, they may have partially executed.";
```

角色由 `InterruptedTurnHistoryMarker`（`tasks/mod.rs:73`）决定：V2 多 agent 用 `developer` 角色，否则 `user` 角色的 `ContextualUserFragment`；可用 `config.agent_interrupt_message_enabled` 关掉（`Disabled`）。标记外层包裹 `<turn_aborted>` XML tag（`turn_aborted.rs:29`）。

被中断/未完成的工具调用，其缺失的 output 由 §5.2 的 `ensure_call_outputs_present` 合成为 `"aborted"`，保证历史配对合法。

### 7.4 TUI 层：Esc vs Ctrl-C 的分工

- **Esc = 中断当前 turn**（默认绑定）：`tui/src/keymap.rs:921` `interrupt_turn: default_bindings![plain(KeyCode::Esc)]`。判定 `should_interrupt_running_task`（`bottom_pane/mod.rs:1300`）：按了 interrupt 键 + 有任务在跑 + 无 modal/popup + 非 vim insert-escape + 不是在打 `/agent` 命令。满足则 `status.interrupt()` 发 `Op::Interrupt`（`bottom_pane/mod.rs:624-630`）。
- **Ctrl-C = 分级退出/中断**：`tui/src/chatwidget/interaction.rs:373` `on_ctrl_c()`。先让 modal/popup/history-search/composer 消费（`bottom_pane/mod.rs:666` `on_ctrl_c` 返回 `CancellationEvent::Handled` 就只清输入不退出）；否则：当前 `DOUBLE_PRESS_QUIT_SHORTCUT_ENABLED = false`（`bottom_pane/mod.rs:169`），走 `interaction.rs:401` 分支——**有活跃工作就发 `interrupt_and_restore_prompt_if_no_output()` 中断（并恢复 prompt），没有活跃工作才 `request_quit_without_confirmation()` 退出**。`arm_quit_shortcut` 会显示 1 秒提示（`QUIT_SHORTCUT_TIMEOUT = 1s`，`bottom_pane/mod.rs:160`）。
- Ctrl-D（`interaction.rs:65`）：`on_ctrl_d` 处理退出。

### 7.5 headless（`codex exec`）中断

`exec/src/lib.rs:881` 单独 `tokio::spawn` 监听 `tokio::signal::ctrl_c()`，收到就往 `interrupt_tx` 发信号；主事件循环 `exec/src/lib.rs:963` 的 `select!` 收到后发 `ClientRequest::TurnInterrupt`（`lib.rs:969`）。turn 若以 `Failed`/`Interrupted` 状态结束会置 `error_seen=true`（`lib.rs:1010`），最终进程非零退出（automation 友好）。

---

## 8. 崩溃后如何恢复（resume / rollout 重建）

Codex **没有进程内 `catch_unwind` 兜住 agent loop 的 panic**（agent loop 死了就是 `InternalAgentDied`：`session/mod.rs:793/824` 在 `submit`/`next_event` 时 channel 关闭即映射为该错误；`InternalAgentDied` 可重试标志为 `true` 但那是给流层用的，实际 agent 线程已死无法自动复活）。崩溃恢复靠的是**持久化 + resume**：

- **每一步写盘**：`RolloutRecorder`（`rollout/src/recorder.rs:84`）把 canonical items 持续追加到 `~/.codex/sessions/rollout-<ts>-<uuid>.jsonl`（JSONL），另有 `state_db.rs` SQLite 索引并存。中断标记在发 `TurnAborted` 前会 `flush_rollout()` 强制落盘（`tasks/mod.rs:880`），保证崩溃点前状态可读。
- **找回最近会话**：`recorder.rs:671` `find_latest_thread_path()`（优先查 SQLite，失败回退文件系统扫描）。
- **重建历史**：`core/src/session/rollout_reconstruction.rs` 把 JSONL 逐条回放成 `ContextManager` 历史；重建时同样跑 §5.2 的规范化（补 `aborted` output / 删孤儿），所以**崩溃时半途的工具调用会被补成 `aborted` 而不会让恢复后的历史非法**。
- **CLI 入口**：`codex resume / fork / archive`（`cli/src/main.rs:181-193`）；`exec` 的 resume 走 `thread/resume`（`exec/src/lib.rs:802-825`）。
- **压缩持久化**：老会话 gzip（`rollout/src/compression.rs`，`thread_manager.rs:283` 起 compression worker）。

即：**恢复是"重放持久化的对话历史"级别的恢复，不是"恢复到崩溃瞬间的内存执行状态"**。正在跑的子进程、未落盘的中间态会丢，靠 `<turn_aborted>` 提示 + `aborted` 合成 output 让模型知情。

---

## 9. 其他值得记的错误路径

- **压缩任务自己的重试**（`core/src/compact.rs:251` loop）：与采样重试同构，但 `ContextWindowExceeded` 时会 `history.remove_first_item()` 从头砍历史后 `retries=0` 重来（`compact.rs:284-293`），保留前缀缓存。`Interrupted`/`TurnAborted` 直接返回。
- **远程压缩 v2** 用独立的、更小的重试预算（`compact_remote_v2.rs:337`，注释 `retry budget smaller than the general Responses stream retry budget`），复用 `handle_retryable_response_stream_error`。
- **turn 顶层错误落地**（`turn.rs:452` `Err(e)` 分支）：非中断错误一律 `emit_turn_error_lifecycle` + `track_turn_codex_error` + 发 `EventMsg::Error(e.to_error_event(None))` 然后 `break` —— **让用户能继续对话**（注释原文 "let the user continue the conversation"），而不是杀掉会话。
- **provider 覆盖**：`model-provider/src/provider.rs:402` 某些 provider 把 `request_max_retries=0, stream_max_retries=0, stream_idle_timeout_ms=5_000` —— 即"不重试、5s 空闲超时"，用于本地/测试类 provider。
- **MCP 工具错误**：`mcp_tool_call.rs:426` 只 `warn!("MCP tool call error: {error:?}")` 后把结果（含 `is_error`）交回；序列化失败等走 `RespondToModel`。MCP 结果同样受事件截断（`truncate_mcp_tool_result_for_event`）。

---

## 10. 关键常量速查表

| 常量 | 值 | 位置 | 含义 |
|---|---|---|---|
| `DEFAULT_REQUEST_MAX_RETRIES` | 4 | model-provider-info/src/lib.rs:28 | unary HTTP 重试 |
| `DEFAULT_STREAM_MAX_RETRIES` | 5 | model-provider-info/src/lib.rs:27 | turn 级流重连 |
| `DEFAULT_STREAM_IDLE_TIMEOUT_MS` | 300_000 (5min) | model-provider-info/src/lib.rs:26 | SSE 空闲超时 |
| `MAX_STREAM/REQUEST_MAX_RETRIES` | 100 | model-provider-info/src/lib.rs:31-33 | 用户配置硬顶 |
| `DEFAULT_WEBSOCKET_CONNECT_TIMEOUT_MS` | 15_000 | model-provider-info/src/lib.rs:29 | WS 连接超时 |
| `INITIAL_DELAY_MS` / `BACKOFF_FACTOR` | 200 / 2.0 | core/src/util.rs:8-9 | turn 级 backoff：200ms·2^(n-1)·jitter(0.9~1.1) |
| base_delay (unary) | 200ms | model-provider-info/src/lib.rs:264 | 传输层 backoff 基数 |
| `DEFAULT_EXEC_COMMAND_TIMEOUT_MS` | 10_000 | core/src/exec.rs:58 | shell 命令默认超时 |
| `IO_DRAIN_TIMEOUT_MS` | 2_000 | core/src/exec.rs:89 | 防管道阻塞看门狗 |
| `CANCELLATION_TERMINATION_GRACE_PERIOD` | 50ms | core/src/exec.rs:66 | 取消时 TERM→KILL 宽限 |
| `EXEC_TIMEOUT_EXIT_CODE` | 124 | core/src/exec.rs:65 | 约定 timeout 退出码 |
| `MAX_EXEC_OUTPUT_DELTAS_PER_CALL` | 10_000 | core/src/exec.rs:80 | 输出事件上限 |
| `GRACEFULL_INTERRUPTION_TIMEOUT_MS` | 100 | core/src/tasks/mod.rs:67 | 中断优雅收尾窗口 |
| `QUIT_SHORTCUT_TIMEOUT` | 1s | tui/src/bottom_pane/mod.rs:160 | Ctrl-C 二次确认窗口 |
| `DOUBLE_PRESS_QUIT_SHORTCUT_ENABLED` | false | tui/src/bottom_pane/mod.rs:169 | 双击退出（当前关） |
| `MAX_CONSECUTIVE_GUARDIAN_DENIALS_PER_TURN` | 3 | core/src/guardian/mod.rs:49 | 审批熔断（连续） |
| `MAX_RECENT_AUTO_REVIEW_DENIALS_PER_TURN` | 10 | core/src/guardian/mod.rs:50 | 审批熔断（窗口内） |
| `AUTO_REVIEW_DENIAL_WINDOW_SIZE` | 50 | core/src/guardian/mod.rs:51 | 审批熔断窗口大小 |
| `ERROR_MESSAGE_UI_MAX_BYTES` | 2048 | protocol/src/error.rs:30 | UI 错误文案上限 |
| `UNEXPECTED_RESPONSE_BODY_MAX_BYTES` | 1000 | protocol/src/error.rs:321 | HTTP body 展示上限 |

---

## 11. 一句话总结每个子问题

- **工具失败**：`RespondToModel(错误文本)` 打包成 `function_call_output{success:false}` 喂回模型，turn 继续；只有 `Fatal` 才杀 turn。
- **工具超时**：shell 默认 10s，超时合成退出码 + `"command timed out after {ms} milliseconds"` 回给模型；另有 2s IO-drain 看门狗防管道卡死。
- **模型输出非法**：参数解析失败 → `"failed to parse function arguments"`；缺 output → 历史规范化自动补 `"aborted"`；非法图片 → 替换占位符 turn 内重试。
- **API 报错**：`map_api_error` 语义化分类；429 不盲重、翻成 UsageLimit/RetryLimit；5xx/超时/断流可重试。
- **重试与退避**：两套指数退避（unary base 200ms×2^n；stream 200ms×2^n），均带 ±10% jitter；stream 最多 5 次、可 WS→HTTPS fallback；服务端可通过 `Stream(_, Some(delay))` / Retry-After 指定退避。
- **卡死/空转检测**：**几乎不做**——无 max_turns，靠 compaction + SSE 5min 空闲超时 + Guardian 审批熔断兜底。
- **崩溃恢复**：无进程内 panic 兜底；靠 JSONL rollout + SQLite 持久化 + resume 重放历史（规范化补齐半途状态）。
- **中断**：`Op::Interrupt`→`abort_all_tasks`，取消令牌 + 100ms 优雅窗口 + 硬 abort，注入 `<turn_aborted>` 提示；TUI 中 Esc=中断、Ctrl-C=分级中断/退出。
