# Codex — State & Context 深度笔记

仓库根：`/home/lsy/project_set/playground/WTFisHarness/codex-src`
本文所有 `文件:行号` 均以 `codex-src/` 为基准（绝对路径 = 仓库根 + 该路径）。

一句话结论：**Codex 的上下文是一个"扁平的 `Vec<ResponseItem>` + 一套增量注入（diff）机制"，不是分层记忆；压缩阈值硬编码为上下文窗口的 90%；默认压缩走服务端（remote v2），本地摘要是 fallback；持久化是 JSONL 事件日志（rollout），resume 靠反向扫描 + 重放。**

---

## 1. 一次请求到底发出了什么：`Prompt`

发给模型的东西被封装成 `Prompt`，注意它**不是**一个纯 messages 数组，而是 4 个并列字段：

```rust
// codex-rs/core/src/client_common.rs
/// API request payload for a single model turn
#[derive(Debug, Clone)]
pub struct Prompt {
    /// Conversation context input items.
    pub input: Vec<ResponseItem>,

    /// Tools available to the model, including additional tools sourced from
    /// external MCP servers.
    pub(crate) tools: Vec<ToolSpec>,

    /// Whether parallel tool calls are permitted for this prompt.
    pub(crate) parallel_tool_calls: bool,

    pub base_instructions: BaseInstructions,

    /// Optional the output schema for the model's response.
    pub output_schema: Option<Value>,

    /// Whether the Responses API should strictly validate `output_schema`.
    pub output_schema_strict: bool,
}
```
`codex-rs/core/src/client_common.rs:17-36`

关键点：**system prompt 走 `base_instructions` 字段（Responses API 的 `instructions`），不占 `input` 数组的第 0 位**。这跟 Chat Completions 风格的 `messages[0] = {"role":"system"}` 完全不同。

组装点：

```rust
// codex-rs/core/src/session/turn.rs
pub(crate) fn build_prompt(
    input: Vec<ResponseItem>,
    router: &ToolRouter,
    turn_context: &TurnContext,
    base_instructions: BaseInstructions,
) -> Prompt {
    Prompt {
        input,
        tools: router.model_visible_specs(),
        parallel_tool_calls: turn_context.model_info.supports_parallel_tool_calls,
        base_instructions,
        output_schema: turn_context.final_output_json_schema.clone(),
        output_schema_strict: !crate::guardian::is_guardian_reviewer_source(
            &turn_context.session_source,
        ),
    }
}
```
`codex-rs/core/src/session/turn.rs:1085-1101`

`input` 的来源是每个 agent loop 迭代**重新克隆整个 history**：

```rust
// codex-rs/core/src/session/turn.rs（turn 主循环内）
let sampling_request_input: Vec<ResponseItem> = async {
    sess.clone_history()
        .await
        .for_prompt(&turn_context.model_info.input_modalities)
}
.instrument(trace_span!("run_turn.prepare_sampling_request_input"))
.await;
```
`codex-rs/core/src/session/turn.rs:272-278`

`base_instructions` 来自 session 配置（不是 turn 级）：`codex-rs/core/src/session/mod.rs:1288-1293`，值最终来自 `codex-rs/models-manager/prompt.md`（可被 models.json / 用户配置覆盖）。

---

## 2. Working context：`ContextManager`

**唯一的"活"上下文容器**，就是一个平铺的 `Vec<ResponseItem>`，没有任何分层/分段/摘要缓存：

```rust
// codex-rs/core/src/context_manager/history.rs
/// Transcript of thread history
#[derive(Debug, Clone, Default)]
pub(crate) struct ContextManager {
    /// The oldest items are at the beginning of the vector.
    items: Vec<ResponseItem>,
    /// Bumped whenever history is rewritten, such as compaction or rollback.
    history_version: u64,
    token_info: Option<TokenUsageInfo>,
    /// Reference context snapshot used for diffing and producing model-visible
    /// settings update items.
    reference_context_item: Option<TurnContextItem>,
    /// World state most recently appended to model-visible history.
    world_state_baseline: Option<WorldStateSnapshot>,
}
```
`codex-rs/core/src/context_manager/history.rs:36-57`

三个字段值得注意：
- `items` — 模型可见的全部历史（含 developer/user/assistant message、reasoning、function call/output）。
- `reference_context_item: Option<TurnContextItem>` — **上下文增量注入的基线**（见 §4）。
- `world_state_baseline: Option<WorldStateSnapshot>` — **环境状态的 diff 基线**（见 §4）。

### 2.1 写入侧：`record_items`（写入即截断）

```rust
// codex-rs/core/src/context_manager/history.rs
/// `items` is ordered from oldest to newest.
pub(crate) fn record_items<I>(&mut self, items: I, policy: TruncationPolicy)
where
    I: IntoIterator,
    I::Item: std::ops::Deref<Target = ResponseItem>,
{
    for item in items {
        let item_ref = item.deref();
        if !is_api_message(item_ref) {
            continue;
        }

        let processed = self.process_item(item_ref, policy);
        self.items.push(processed);
    }
}
```
`codex-rs/core/src/context_manager/history.rs:120-135`

`process_item` 只对 `FunctionCallOutput` / `CustomToolCallOutput` 做截断，且给了 20% 的序列化余量：

```rust
fn process_item(&self, item: &ResponseItem, policy: TruncationPolicy) -> ResponseItem {
    let policy_with_serialization_budget = policy * 1.2;
    ...
}
```
`codex-rs/core/src/context_manager/history.rs:370-371`

**工具输出截断是"写入历史时"就发生的，不可逆**（原文永远进不了 history）。

### 2.2 读出侧：`for_prompt`（消费时归一化）

```rust
pub(crate) fn for_prompt(mut self, input_modalities: &[InputModality]) -> Vec<ResponseItem> {
    self.normalize_history(input_modalities);
    self.items
}
```
`codex-rs/core/src/context_manager/history.rs:141-144`

`normalize_history` 强制三条不变式：

```rust
/// This function enforces a couple of invariants on the in-memory history:
/// 1. every call (function/custom) has a corresponding output entry
/// 2. every output has a corresponding call entry
/// 3. when images are unsupported, image content is stripped from messages and tool outputs
fn normalize_history(&mut self, input_modalities: &[InputModality]) {
    normalize::ensure_call_outputs_present(&mut self.items);
    normalize::remove_orphan_outputs(&mut self.items);
    normalize::strip_images_when_unsupported(input_modalities, &mut self.items);
}
```
`codex-rs/core/src/context_manager/history.rs:355-368`

缺失的 tool output 会被补成字符串 `"aborted"`：`codex-rs/core/src/context_manager/normalize.rs:56 / :91 / :110`。这是"中断后 resume 不炸 API"的关键补丁。

---

## 3. Token 估算：纯字节启发式，没有 tokenizer

Codex **不引入 tiktoken**，只用 4 bytes/token 的粗估：

```rust
// codex-rs/utils/string/src/truncate.rs
const APPROX_BYTES_PER_TOKEN: usize = 4;

pub fn approx_token_count(text: &str) -> usize {
    let len = text.len();
    len.saturating_add(APPROX_BYTES_PER_TOKEN.saturating_sub(1)) / APPROX_BYTES_PER_TOKEN
}

pub fn approx_bytes_for_tokens(tokens: usize) -> usize {
    tokens.saturating_mul(APPROX_BYTES_PER_TOKEN)
}
```
`codex-rs/utils/string/src/truncate.rs:4, 71-78`

`ContextManager::estimate_token_count` 把 base_instructions + 每个 item 的 **serde_json 序列化长度** 加起来：`codex-rs/core/src/context_manager/history.rs:162-185, 519-578`。注释自己承认：

> `// Estimate token usage using byte-based heuristics from the truncation helpers.`
> `// This is a coarse lower bound, not a tokenizer-accurate count.`
> `codex-rs/core/src/context_manager/history.rs:160-161`

几个特判常量（图片/reasoning 不能按字节算）：
- `RESIZED_IMAGE_BYTES_ESTIMATE: i64 = 7373;`（≈1844 tokens）`history.rs:528`
- `ORIGINAL_IMAGE_PATCH_SIZE: u32 = 32;` / `ORIGINAL_IMAGE_MAX_PATCHES: usize = 10_000;` `history.rs:532-536`
- 加密 reasoning：`encoded_len * 3 / 4 - 650` `history.rs:507-513`
- 加密 function output：`encoded_len * 9 / 16` `history.rs:515-517`

**真正用于压缩判断的是服务端返回的 `TokenUsage`，估算只是补丁**：

```rust
/// When true, the server already accounted for past reasoning tokens and
/// the client should not re-estimate them.
pub(crate) fn get_total_token_usage(&self, server_reasoning_included: bool) -> i64 {
    let last_tokens = self.token_info.as_ref()
        .map(|info| info.last_token_usage.total_tokens).unwrap_or(0);
    let items_after_last_model_generated_tokens = self
        .items_after_last_model_generated_item()
        .iter().map(estimate_item_token_count).fold(0i64, i64::saturating_add);
    if server_reasoning_included {
        last_tokens.saturating_add(items_after_last_model_generated_tokens)
    } else {
        last_tokens
            .saturating_add(self.get_non_last_reasoning_items_tokens())
            .saturating_add(items_after_last_model_generated_tokens)
    }
}
```
`codex-rs/core/src/context_manager/history.rs:326-346`

即：**服务端上次报的 total_tokens + 之后本地新增 item 的估算值**。这是个混合口径。

---

## 4. Codex 的独门设计：上下文"增量注入"（context diffing）

大多数 harness 每轮都把 environment/system 上下文重新拼一遍。Codex 不是——它只在**第一轮**注入全量 initial context，之后每轮只注入**变化的部分**。

### 4.1 全量 vs 增量的判定

```rust
// codex-rs/core/src/session/mod.rs
pub(crate) async fn record_context_updates_and_set_reference_context_item(
    &self,
    step_context: &StepContext,
) -> Arc<WorldState> {
    let turn_context = step_context.turn.as_ref();
    let reference_context_item = {
        let state = self.state.lock().await;
        state.reference_context_item()
    };
    let turn_context_item = turn_context.to_turn_context_item();
    let turn_context_changed = reference_context_item.as_ref() != Some(&turn_context_item);
    let should_inject_full_context = reference_context_item.is_none();
    ...
```
`codex-rs/core/src/session/mod.rs:3579-3592`

- `reference_context_item == None` → 注全量（`build_initial_context_with_world_state_and_mcp`）
- 否则 → 只发 `build_settings_update_items` 产出的 diff

调用点在 `run_turn` 开头：`codex-rs/core/src/session/turn.rs:169-173`。

### 4.2 全量 initial context 里都有什么

`build_initial_context_with_world_state_and_mcp` (`codex-rs/core/src/session/mod.rs:3187-3489`) 把内容分三桶：`developer_sections` / `contextual_user_sections` / `separate_developer_sections`，最后合成 ResponseItem。清单（按代码顺序）：

| 内容 | 条件 | 行号 |
|---|---|---|
| `<model_switch>` 指令 | 模型换了 | `mod.rs:3213-3220` |
| PermissionsInstructions（沙箱/审批解释） | `include_permissions_instructions` | `mod.rs:3221-3247` |
| developer_instructions（含 guardian policy） | 非空 | `mod.rs:3248-3257` |
| CollaborationModeInstructions | `include_collaboration_mode_instructions` | `mod.rs:3258-3264` |
| Realtime start/end 指令 | realtime 切换 | `mod.rs:3265-3271` |
| PersonalitySpecInstructions | `Feature::Personality` | `mod.rs:3272-3288` |
| AvailableSkillsInstructions | `include_skill_instructions`，**带 metadata budget** | `mod.rs:3289-3315` |
| RecommendedPluginsInstructions | tool_suggest | `mod.rs:3316-3339` |
| extension context contributors（thread + turn 级） | 扩展注册 | `mod.rs:3340-3373` |
| TokenBudgetContext + ContextWindowGuidance | `Feature::TokenBudget` | `mod.rs:3374-3429` |
| **WorldState.render_full()**（AGENTS.md / environment / apps / plugins） | — | `mod.rs:3430-3436` |
| MultiAgentModeInstructions | multi-agent | `mod.rs:3459-3463` |

注意 skills 是有预算裁剪的：`default_skill_metadata_budget(turn_context.model_info.context_window)` (`mod.rs:3293`)。

### 4.3 diff 是怎么算的

两条独立的 diff 通道：

**(a) TurnContext diff** — 六个可能变化的设置：

```rust
// codex-rs/core/src/context_manager/updates.rs
pub(crate) fn build_settings_update_items(
    previous: Option<&TurnContextItem>,
    previous_turn_settings: Option<&PreviousTurnSettings>,
    next: &TurnContext,
    exec_policy: &Policy,
    personality_feature_enabled: bool,
) -> Vec<ResponseItem> {
    // TODO(ccunningham): build_settings_update_items still does not cover every
    // model-visible item emitted by build_initial_context. Persist the remaining
    // inputs or add explicit replay events so fork/resume can diff everything
    // deterministically.
    let developer_update_sections = [
        // Keep model-switch instructions first so model-specific guidance is read before
        // any other context diffs on this turn.
        build_model_instructions_update_item(previous_turn_settings, next),
        build_permissions_update_item(previous, next, exec_policy),
        build_collaboration_mode_update_item(previous, next),
        build_multi_agent_mode_update_item(previous, next),
        build_realtime_update_item(previous, previous_turn_settings, next),
        build_personality_update_item(previous, next, personality_feature_enabled),
    ]
    .into_iter()
    .flatten()
    .collect();

    build_developer_update_item(developer_update_sections)
        .into_iter()
        .collect()
}
```
`codex-rs/core/src/context_manager/updates.rs:240-268`

⚠️ 那个 TODO 是个真实的已知缺口：**diff 覆盖不全 initial context**。

**(b) WorldState diff** — RFC 7386 JSON Merge Patch：

```rust
// codex-rs/core/src/context/world_state/mod.rs
/// Returns the RFC 7386 merge patch that advances `previous` to `self`.
pub(crate) fn merge_patch_from(&self, previous: &Self) -> Option<Value> {
    let previous = Value::Object(previous.sections.clone().into_iter().collect());
    let current = Value::Object(self.sections.clone().into_iter().collect());
    create_merge_patch(&previous, &current)
}
```
`codex-rs/core/src/context/world_state/mod.rs:224-229`

WorldState 由若干 section 组成，注册在 `codex-rs/core/src/session/world_state.rs:31-53`：`AgentsMdState`（AGENTS.md）、`EnvironmentsState`（cwd/sandbox/subagents）、apps、plugins。渲染有三档：`render_full()` / `render_diff(&snapshot)` / `render_history_diff(prev, items)`（`world_state/mod.rs:282-310`，后者能识别"历史里那段 fragment 被压缩掉了 → 重新全量渲染"）。

---

## 5. 压缩（Compaction）

### 5.1 阈值：**上下文窗口的 90%**，硬编码

```rust
// codex-rs/protocol/src/openai_models.rs
pub fn resolved_context_window(&self) -> Option<i64> {
    self.context_window.or(self.max_context_window)
}

pub fn auto_compact_token_limit(&self) -> Option<i64> {
    let context_limit = self
        .resolved_context_window()
        .map(|context_window| (context_window * 9) / 10);
    let config_limit = self.auto_compact_token_limit;
    if let Some(context_limit) = context_limit {
        return Some(
            config_limit.map_or(context_limit, |limit| std::cmp::min(limit, context_limit)),
        );
    }
    config_limit
}
```
`codex-rs/protocol/src/openai_models.rs:448-463`

字段注释也写死了这一点：

> `/// Token threshold for automatic compaction. When omitted, core derives it`
> `/// from `context_window` (90%). When provided, core clamps it to 90% of the`
> `/// context window when available.`
> `codex-rs/protocol/src/openai_models.rs:406-408`

**实际数值**：`codex-rs/models-manager/models.json` 里所有模型的 `auto_compact_token_limit` 都是 `null`（`models.json:27, 140, 251, 358, 463, 563, 658, 753`），所以全部走 90% 派生：
- `context_window: 372000` → 阈值 **334,800**（`models.json:25`）
- `context_window: 272000` → 阈值 **244,800**（`models.json:356`）

用户可用 `model_auto_compact_token_limit` 覆盖（`codex-rs/core/src/config/mod.rs:637`），但会被 clamp 到 90% 以下。

另一个相关常量：`effective_context_window_percent` 默认 **95**（`codex-rs/protocol/src/openai_models.rs:348, 708`），用于 skills metadata 之类的预算，不参与压缩判断。

### 5.2 阈值 scope：Total vs BodyAfterPrefix

```rust
// codex-rs/core/src/session/context_window.rs
pub(crate) async fn context_window_token_status(
    sess: &Session,
    turn_context: &TurnContext,
) -> ContextWindowTokenStatus {
    let active_context_tokens = sess.get_total_token_usage().await;

    let (auto_compact_scope_tokens, auto_compact_scope_limit, body_window) =
        match turn_context.config.model_auto_compact_token_limit_scope {
            AutoCompactTokenLimitScope::Total => (
                active_context_tokens,
                turn_context.model_info.auto_compact_token_limit(),
                None,
            ),
            AutoCompactTokenLimitScope::BodyAfterPrefix => {
                let window = sess.auto_compact_window_snapshot().await;
                let baseline = window.prefill_input_tokens.unwrap_or(active_context_tokens);
                ...
                (
                    active_context_tokens.saturating_sub(baseline),
                    scope_limit,
                    ...
                )
            }
        };
    ...
    let token_limit_reached = auto_compact_scope_limit
        .is_some_and(|limit| auto_compact_scope_tokens >= limit)
        || full_context_window_limit_reached;
```
`codex-rs/core/src/session/context_window.rs:24-71`

- `Total`：整个 active context ≥ 90% 窗口 → 压缩。
- `BodyAfterPrefix`：只统计"本压缩窗口开始以后新增的 body tokens"（减去 prefill 基线），另加一条硬约束"active ≥ 完整 context_window 也触发"。prefill 基线由服务端第一次 usage 采样确定，见 `codex-rs/core/src/state/auto_compact_window.rs:99-121`。

### 5.3 四个触发点

| # | 位置 | 条件 | Reason / Phase |
|---|---|---|---|
| 1 | `run_pre_sampling_compact` — `turn.rs:799-822` | turn 开始前 `token_status.token_limit_reached` | `ContextLimit` / `PreTurn` |
| 2 | turn 主循环 post-sampling — `turn.rs:347-370` | `needs_follow_up && (take_new_context_window_request() \|\| token_limit_reached)` | `ContextLimit` / `MidTurn` |
| 3 | `maybe_run_previous_model_inline_compact` — `turn.rs:858-940` | `comp_hash` 变了，或换到更小窗口的模型 | `CompHashChanged` / `ModelDownshift`，`PreTurn` |
| 4 | `Op::Compact` — `handlers.rs:814-817` → `tasks/compact.rs` | 用户 `/compact` | `UserRequested` / `StandaloneTurn` |

触发点 2 的原文：

```rust
// codex-rs/core/src/session/turn.rs
// as long as compaction works well in getting us way below the token limit, we shouldn't worry about being in an infinite loop.
if needs_follow_up
    && (sess.take_new_context_window_request().await || token_limit_reached)
{
    if let Err(err) = run_auto_compact(
        &sess,
        Arc::clone(&step_context),
        /*fallback_step_context*/ None,
        &mut client_session,
        InitialContextInjection::BeforeLastUserMessage(Arc::clone(&world_state)),
        CompactionReason::ContextLimit,
        CompactionPhase::MidTurn,
    )
    .await
    { ... }
    can_drain_pending_input = !model_needs_follow_up;
    continue;
}
```
`codex-rs/core/src/session/turn.rs:346-370`

注意 `take_new_context_window_request()` —— **模型可以自己要求开新窗口**（见 §7）。

触发点 3 的降级判定（换模型时）：

```rust
let previous_model_limit_reached = match turn_context.config.model_auto_compact_token_limit_scope {
    AutoCompactTokenLimitScope::Total => {
        let new_auto_compact_limit = turn_context.model_info
            .auto_compact_token_limit().unwrap_or(i64::MAX);
        active_context_tokens > new_auto_compact_limit
            || active_context_tokens >= new_context_window
    }
    AutoCompactTokenLimitScope::BodyAfterPrefix => active_context_tokens >= new_context_window,
};
let should_run = previous_model_limit_reached
    && previous_model_turn_context.model_info.slug != turn_context.model_info.slug
    && old_context_window > new_context_window;
```
`codex-rs/core/src/session/turn.rs:901-926`

### 5.4 三种压缩实现（分派在 `run_auto_compact`）

```rust
// codex-rs/core/src/session/turn.rs:955-1010（run_auto_compact）
if turn_context.config.features.enabled(Feature::TokenBudget) {
    crate::compact_token_budget::run_inline_auto_compact_task(...).await?;   // (C)
    return Ok(());
}
if should_use_remote_compact_task(turn_context.provider.info()) {
    if turn_context.config.features.enabled(Feature::RemoteCompactionV2) {
        run_inline_remote_auto_compact_task_v2(...).await?;                   // (A) 默认
        return Ok(());
    }
    run_inline_remote_auto_compact_task(...)                                  // (B) 老 remote
}
// 否则 fallback 到本地 compact.rs
```

**哪条是默认路径？**
- `supports_remote_compaction()` → `self.is_openai() || is_azure_responses_provider(...)`（`codex-rs/model-provider-info/src/lib.rs:414-416`）→ 对官方 OpenAI provider **恒真**。
- `Feature::RemoteCompactionV2` → `stage: Stage::Stable, default_enabled: true`（`codex-rs/features/src/lib.rs:1349-1354`）。
- `Feature::TokenBudget` → `stage: Stage::UnderDevelopment, default_enabled: false`（`codex-rs/features/src/lib.rs:1235-1240`）。

⇒ **默认走 (A) remote compaction v2**。本地摘要（`compact.rs`）只在非 OpenAI provider（ollama / lmstudio / 第三方）时才跑。这点很容易看漏。

#### (A) Remote v2 — `codex-rs/core/src/compact_remote_v2.rs`

服务端做摘要，客户端负责决定"保留什么"：

```rust
const RETAINED_MESSAGE_TOKEN_BUDGET: usize = 64_000;
const MAX_REMOTE_COMPACTION_V2_STREAM_RETRIES: u64 = 2;
```
`codex-rs/core/src/compact_remote_v2.rs:53, 56`

```rust
fn build_v2_compacted_history(
    prompt_input: &[ResponseItem],
    compaction_output: ResponseItem,
) -> (Vec<ResponseItem>, usize) {
    let retained = prompt_input
        .iter()
        .filter(|item| is_retained_for_remote_compaction_v2(item))
        .filter(|item| should_keep_compacted_history_item(item))
        .cloned()
        .collect::<Vec<_>>();
    let mut retained =
        truncate_retained_messages_for_remote_compaction(retained, RETAINED_MESSAGE_TOKEN_BUDGET);
    let retained_image_count = retained.iter().map(retained_input_image_count).sum::<usize>();
    retained.push(compaction_output);
    (retained, retained_image_count)
}

fn is_retained_for_remote_compaction_v2(item: &ResponseItem) -> bool {
    let ResponseItem::Message { role, .. } = item else {
        return false;
    };
    matches!(role.as_str(), "user" | "developer" | "system")
}
```
`codex-rs/core/src/compact_remote_v2.rs:430-456`

即：**只保留 user/developer/system 消息（上限 64k tokens，从新到旧塞），扔掉所有 assistant/reasoning/tool call/output，再把服务端返回的 compaction item 追在最后。**

请求上打了 `CodexResponsesRequestKind::Compaction(metadata)` → metadata 里 `("compaction", Some(metadata))`（`codex-rs/core/src/responses_metadata.rs:115-129`），服务端据此走压缩专用路径。

#### (B) 本地摘要 — `codex-rs/core/src/compact.rs`

摘要 prompt（全文，很短）：

```markdown
<!-- codex-rs/prompts/templates/compact/prompt.md -->
You are performing a CONTEXT CHECKPOINT COMPACTION. Create a handoff summary for another LLM that will resume the task.

Include:
- Current progress and key decisions made
- Important context, constraints, or user preferences
- What remains to be done (clear next steps)
- Any critical data, examples, or references needed to continue

Be concise, structured, and focused on helping the next LLM seamlessly continue the work.
```

摘要前缀（贴回历史时的引导语）：

```markdown
<!-- codex-rs/prompts/templates/compact/summary_prefix.md -->
Another language model started to solve this problem and produced a summary of its thinking process. You also have access to the state of the tools that were used by that language model. Use this to build on the work that has already been done and avoid duplicating work. Here is the summary produced by the other language model, use the information in this summary to assist with your own analysis:
```

加载：`codex-rs/prompts/src/compact.rs:1-2`（`SUMMARIZATION_PROMPT` / `SUMMARY_PREFIX`）。可被 `config.compact_prompt` 覆盖（`codex-rs/core/src/compact.rs:98-102`）。

压缩后的新历史 = **最近的 user 消息（预算 20k tokens）+ summary**：

```rust
const COMPACT_USER_MESSAGE_MAX_TOKENS: usize = 20_000;
```
`codex-rs/core/src/compact.rs:53`

```rust
fn build_compacted_history_with_limit(
    mut history: Vec<ResponseItem>,
    user_messages: &[CompactedUserMessage],
    summary_text: &str,
    max_tokens: usize,
) -> Vec<ResponseItem> {
    let mut selected_messages: Vec<CompactedUserMessage> = Vec::new();
    if max_tokens > 0 {
        let mut remaining = max_tokens;
        for message in user_messages.iter().rev() {      // 从新到旧
            if remaining == 0 { break; }
            let tokens = approx_token_count(&message.message);
            if tokens <= remaining {
                selected_messages.push(message.clone());
                remaining = remaining.saturating_sub(tokens);
            } else {
                let truncated = truncate_text(&message.message, TruncationPolicy::Tokens(remaining));
                selected_messages.push(CompactedUserMessage { message: truncated, .. });
                break;
            }
        }
        selected_messages.reverse();
    }
    // push 选中的 user messages …
    // 最后 push summary（role = "user"！）
    history.push(ResponseItem::Message {
        id: None,
        role: "user".to_string(),
        content: vec![ContentItem::InputText { text: summary_text }],
        phase: None,
        internal_chat_message_metadata_passthrough: None,
    });
    history
}
```
`codex-rs/core/src/compact.rs:598-659`

**summary 是以 `role: "user"` 塞回去的**，不是 system/assistant。`is_summary_message()` 靠 `SUMMARY_PREFIX\n` 前缀识别（`compact.rs:524-526`）。

压缩过程本身如果又爆窗口，就从头删 item 重试（保 prefix cache）：

```rust
Err(e @ CodexErr::ContextWindowExceeded) => {
    if turn_input_len > 1 {
        // Trim from the beginning to preserve cache (prefix-based) and keep recent messages intact.
        error!("Context window exceeded while compacting; removing oldest history item. Error: {e}");
        history.remove_first_item();
        retries = 0;
        continue;
    }
    ...
}
```
`codex-rs/core/src/compact.rs:284-299`

#### (C) TokenBudget 模式 — 根本不摘要

```rust
/// Runs token-budget inline auto-compaction as a normal compaction lifecycle.
///
/// Token-budget compaction skips model/server summarization and installs a fresh context window
/// instead. It is still modeled as compaction so compact hooks and `ContextCompaction` turn items
/// observe the same lifecycle as local or remote compaction.
```
`codex-rs/core/src/compact_token_budget.rs:44-48`

直接 `sess.start_new_context_window(...)` → 历史被替换成"只有 initial context"（`codex-rs/core/src/session/mod.rs:3528-3559`）。等于 `/clear` + 保留系统上下文。这个 feature 默认关。

### 5.5 InitialContextInjection：压缩后要不要重注上下文

```rust
/// Pre-turn/manual compaction variants use `DoNotInject`: they replace history with a summary and
/// clear `reference_context_item`, so the next regular turn will fully reinject initial context
/// after compaction.
///
/// Mid-turn compaction must use `BeforeLastUserMessage` because the model is trained to see the
/// compaction summary as the last item in history after mid-turn compaction; we therefore inject
/// initial context into the replacement history just above the last real user message.
#[derive(Debug)]
pub(crate) enum InitialContextInjection {
    BeforeLastUserMessage(Arc<WorldState>),
    DoNotInject,
}
```
`codex-rs/core/src/compact.rs:57-68`

"the model is trained to see the compaction summary as the last item" —— **摘要必须是历史最后一项**，所以 mid-turn 压缩要把 initial context 插到"最后一条真实 user 消息之前"，见 `insert_initial_context_before_last_real_user_or_summary()` (`compact.rs:538-583`)。

### 5.6 压缩窗口（AutoCompactWindow）

每次压缩会推进一个"窗口"计数 + 换新 UUIDv7：

```rust
pub(super) fn advance(&mut self) -> (u64, AutoCompactWindowIds) {
    self.window_number = self.window_number.saturating_add(1);
    self.ids.previous_window_id = Some(self.ids.window_id);
    self.ids.window_id = Uuid::now_v7();
    self.new_context_window_requested = false;
    self.token_budget_reminder_delivered = false;
    (self.window_number, self.ids)
}
```
`codex-rs/core/src/state/auto_compact_window.rs:73-81`

`window_id = "{thread_id}:{window_number}"` 用于 telemetry / reminder 去重（`codex-rs/core/src/session/mod.rs:3507-3512`）。

压缩完还会强制发一条警告：

> `"Heads up: Long threads and multiple compactions can cause the model to be less accurate. Start a new thread when possible to keep threads small and targeted."`
> `codex-rs/core/src/compact.rs:372-375`

---

## 6. 历史裁剪的全部手段

| 手段 | 函数 | 何时 | 行号 |
|---|---|---|---|
| **工具输出截断（写入时）** | `truncate_function_output_payload` | 每次 record_items | `context_manager/history.rs:463-480` |
| **中间截断（保头尾）** | `truncate_middle_with_token_budget` | 上面调用 | `utils/string/src/truncate.rs:15-35` |
| **删最旧一条（含配对）** | `remove_first_item` | 压缩时爆窗口 | `context_manager/history.rs:187-198` |
| **回滚 N 个用户轮** | `drop_last_n_user_turns` | `Op::ThreadRollback` | `context_manager/history.rs:256-279` |
| **整体替换** | `replace` | 压缩 / resume | `context_manager/history.rs:200-204` |
| **图片剥离** | `strip_images_when_unsupported` | for_prompt 时 | `context_manager/normalize.rs:318` |
| **坏图替换** | `replace_last_turn_images("Invalid image")` | API 报 InvalidImageRequest | `history.rs:208-238` + `turn.rs:424-433` |

工具输出默认预算（models.json 全部模型一致）：

```json
"truncation_policy": {
  "mode": "tokens",
  "limit": 10000
},
```
`codex-rs/models-manager/models.json:15-18`

（`openai_models.rs:701` 的 fallback 默认值是 `TruncationPolicyConfig::bytes(10_000)`，即 10KB — 比 models.json 的 10k tokens ≈ 40KB 更小。）

截断标记格式：

```rust
fn format_truncation_marker(use_tokens: bool, removed_count: u64) -> String {
    if use_tokens {
        format!("…{removed_count} tokens truncated…")
    } else {
        format!("…{removed_count} chars truncated…")
    }
}
```
`codex-rs/utils/string/src/truncate.rs:131-137`

预算对半分给头尾：`fn split_budget(budget) -> (budget/2, budget - budget/2)`（`truncate.rs:124-127`）。

**注意：Codex 没有"滑动窗口丢弃旧消息"这种常规裁剪。** 除了压缩，历史只增不减（`remove_first_item` 只在压缩自身爆窗口时用）。

---

## 7. 模型可以自己管理上下文

两个内置工具让模型主动操作上下文，这是 Codex 比较少见的设计：

**`new_context`** — 模型主动要求开新窗口（不摘要）：

```rust
pub(crate) const NEW_CONTEXT_WINDOW_MESSAGE: &str =
    "A new context window will start without summarizing conversation history.";
...
invocation.session.request_new_context_window().await;
```
`codex-rs/core/src/tools/handlers/new_context_window.rs:13-14, 34`

它设置 `new_context_window_requested = true`（`state/auto_compact_window.rs:87-89`），下一次 turn 循环的 `take_new_context_window_request()` 会消费它并触发压缩（`turn.rs:347-348`）。

**`get_context_remaining`** — 模型查询还剩多少 token：

```rust
let token_status = crate::session::context_window::context_window_token_status(
    invocation.session.as_ref(),
    invocation.turn.as_ref(),
).await;
Ok(boxed_tool_output(GetContextRemainingOutput::new(
    token_status.tokens_until_compaction,
)))
```
`codex-rs/core/src/tools/handlers/get_context_remaining.rs:77-86`

返回的是 `tokens_until_compaction`（到压缩阈值的距离，不是到 context_window 的距离）：

```rust
let tokens_until_compaction = match (auto_compact_scope_remaining, full_context_remaining) {
    (Some(scope_remaining), Some(full_remaining)) => Some(scope_remaining.min(full_remaining)),
    (scope_remaining, full_remaining) => scope_remaining.or(full_remaining),
};
```
`codex-rs/core/src/session/context_window.rs:77-80`

还有一条被动的 **token budget reminder**（`Feature::TokenBudget` 开启时）：剩余 token 低于 `reminder_threshold_tokens` 时，往历史里插一条提醒 fragment，每个窗口只发一次（`claim_token_budget_reminder()`）：`codex-rs/core/src/session/token_budget.rs:6-40`。

---

## 8. Durable state：Rollout JSONL 事件日志

### 8.1 文件位置与格式

```
~/.codex/sessions/<YYYY>/<MM>/<DD>/rollout-<YYYY-MM-DDThh-mm-ss>-<thread_id>.jsonl
```

```rust
let filename = format!("rollout-{date_str}-{conversation_id}.jsonl");
```
`codex-rs/rollout/src/recorder.rs:1526`（目录按 年/月/日 分层：`recorder.rs:1512-1516`；`SESSIONS_SUBDIR = "sessions"`：`rollout/src/lib.rs:23`）

每行一个 `RolloutLine`：

```rust
#[derive(Serialize, Deserialize, Clone, JsonSchema)]
pub struct RolloutLine {
    pub timestamp: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub ordinal: Option<u64>,
    #[serde(flatten)]
    pub item: RolloutItem,
}
```
`codex-rs/protocol/src/protocol.rs:3334-3341`

```rust
pub enum RolloutItem {
    SessionMeta(SessionMetaLine),
    ResponseItem(ResponseItem),
    /// Legacy delivery item reconstructed as a model-visible `agent_message`.
    InterAgentCommunication(InterAgentCommunication),
    /// Local delivery metadata that is not part of the Responses API item.
    InterAgentCommunicationMetadata { trigger_turn: bool },
    Compacted(CompactedItem),
    TurnContext(TurnContextItem),
    WorldState(WorldStateItem),
    EventMsg(EventMsg),
}
```
`codex-rs/protocol/src/protocol.rs:3141-3154`

⇒ **这是一个事件日志，不是 messages 数组的快照。** history 只是 `ResponseItem` 那一类；`TurnContext` / `WorldState` / `Compacted` / `EventMsg` 是"重建 history 所需的元数据"。

写入是逐行 append + 每行 flush（无 batch）：

```rust
async fn write_line(&mut self, item: &impl serde::Serialize) -> std::io::Result<()> {
    let mut json = serde_json::to_string(item)?;
    json.push('\n');
    self.file.write_all(json.as_bytes()).await?;
    self.file.flush().await?;
    Ok(())
}
```
`codex-rs/rollout/src/recorder.rs:1869-1875`

⇒ **崩溃安全性就来自这里：每一行写完立即 flush。**

### 8.2 哪些东西写盘：`policy.rs`

```rust
// codex-rs/rollout/src/policy.rs
pub fn is_persisted_rollout_item(item: &RolloutItem, history_mode: ThreadHistoryMode) -> bool {
    match item {
        RolloutItem::ResponseItem(item) => should_persist_response_item(item),
        RolloutItem::InterAgentCommunication(_)
        | RolloutItem::InterAgentCommunicationMetadata { .. } => true,
        RolloutItem::EventMsg(ev) => should_persist_event_msg(ev, history_mode),
        // Persist Codex executive markers so we can analyze flows (e.g., compaction, API turns).
        RolloutItem::Compacted(_)
        | RolloutItem::TurnContext(_)
        | RolloutItem::WorldState(_)
        | RolloutItem::SessionMeta(_) => true,
    }
}
```
`codex-rs/rollout/src/policy.rs:7-20`

EventMsg 只持久化 7 类"durable"事件：`ItemCompleted / TokenCount / ThreadGoalUpdated / ThreadRolledBack / TurnAborted / TurnStarted / TurnComplete / ThreadSettingsApplied`（`policy.rs:89-101`）。所有的 Begin/Delta/审批请求/错误都是 transient，不写盘（`policy.rs:114-172`）。

⚠️ 一个坑：`ResponseItem::AdditionalTools` 和 `CompactionTrigger` **不写盘**（`policy.rs:53-56`），`ResponseItem::Other` 也不写。

`ThreadHistoryMode` 有 `Legacy` / `Paginated` 两套（默认 `Legacy`：`protocol.rs:697-701`），决定是存 `EventMsg::UserMessage/AgentMessage`（legacy）还是 `EventMsg::ItemCompleted(TurnItem)`（paginated）。**新旧两套格式并存**。

另外 `codex-rs/rollout/src/state_db.rs` 是并行的 SQLite 索引层（配 `codex-rs/state/` crate），JSONL 仍是权威真源。

---

## 9. 崩溃后 resume / fork

### 9.1 三种初始历史

```rust
pub enum InitialHistory {
    New,
    Cleared,
    Resumed(ResumedHistory),
    Forked(Vec<RolloutItem>),
}
```
`codex-rs/protocol/src/protocol.rs:2501-2507`

- `Resumed` → 继续写**同一个** rollout 文件（`RolloutRecorderParams::Resume { path }`，`recorder.rs:105-107`）
- `Forked` → 新建 rollout 文件，把 items 全量复写一遍（`session/mod.rs:1400-1406`）+ `ensure_rollout_materialized()`

CLI 面：`codex resume` / `codex fork`（`codex-rs/cli/src/main.rs:181-193`，Fork 定义 `:374-381`）。

### 9.2 重建算法：反向扫描 + 正向重放

核心函数：`Session::reconstruct_history_from_rollout`（`codex-rs/core/src/session/rollout_reconstruction.rs:113-440`）。

**Step 1 — 反向扫描（newest → oldest）**，按 turn 切成 segment，收集四样东西：
- `base_replacement_history` — 最新一个带 `replacement_history` 的 `Compacted` item。**找到它就等于找到了历史的"基线快照"**，比它更老的 rollout item 全部不影响结果：
  ```rust
  if active_segment.base_replacement_history.is_none()
      && let Some(replacement_history) = &compacted.replacement_history
  {
      active_segment.base_replacement_history = Some(replacement_history);
      rollout_suffix = &rollout_items[index + 1..];
  }
  ```
  `rollout_reconstruction.rs:181-186`
- `previous_turn_settings`（model / comp_hash / realtime_active）
- `reference_context_item` — 三态枚举 `NeverSet` / `Cleared` / `Latest(..)`（`rollout_reconstruction.rs:29-43`）。**压缩会 `Cleared` 掉基线**（`:175-180`），意味着 resume 后下一轮要全量重注上下文。
- `world_state_replay` — 待重放的 WorldState 全量/patch 序列

早停条件：

```rust
if base_replacement_history.is_some()
    && previous_turn_settings.is_some()
    && !matches!(reference_context_item, TurnReferenceContextItem::NeverSet)
{
    // At this point we have both eager resume metadata values and the replacement-
    // history base for the surviving tail, so older rollout items cannot affect this
    // result.
    break;
}
```
`rollout_reconstruction.rs:286-294`

**Step 2 — 正向重放 suffix**：从 base 开始，按顺序 `record_items` / `replace` / `drop_last_n_user_turns`：

```rust
for item in rollout_suffix {
    match item {
        RolloutItem::ResponseItem(response_item) => {
            history.record_items(std::iter::once(response_item),
                turn_context.model_info.truncation_policy.into());
        }
        RolloutItem::InterAgentCommunication(communication) => { ... }
        RolloutItem::Compacted(compacted) => {
            if let Some(replacement_history) = &compacted.replacement_history {
                history.replace(replacement_history.clone());
            } else {
                saw_legacy_compaction_without_replacement_history = true;
                // ... 用 collect_user_messages + build_compacted_history 重建
            }
        }
        RolloutItem::EventMsg(EventMsg::ThreadRolledBack(rollback)) => {
            history.drop_last_n_user_turns(rollback.num_turns);
        }
        _ => {}
    }
}
```
`rollout_reconstruction.rs:325-373`

**Step 3 — WorldState 重放**（先 reverse 回时间序，然后 full → patch 依次应用）：`rollout_reconstruction.rs:387-422`。

### 9.3 Rollback（回滚 N 个用户轮）

`Op::ThreadRollback { num_turns }` → `handlers.rs:463-488`（**turn 进行中拒绝回滚**）→ `ContextManager::drop_last_n_user_turns()`：

```rust
pub(crate) fn drop_last_n_user_turns(&mut self, num_turns: u32) {
    if num_turns == 0 { return; }
    let snapshot = self.items.clone();
    let user_positions = user_message_positions(&snapshot);
    let Some(&first_instruction_turn_idx) = user_positions.first() else {
        self.replace(snapshot);
        return;
    };
    let n_from_end = usize::try_from(num_turns).unwrap_or(usize::MAX);
    let mut cut_idx = if n_from_end >= user_positions.len() {
        first_instruction_turn_idx
    } else {
        user_positions[user_positions.len() - n_from_end]
    };
    cut_idx = self.trim_pre_turn_context_updates(&snapshot, first_instruction_turn_idx, cut_idx);
    self.replace(snapshot[..cut_idx].to_vec());
}
```
`codex-rs/core/src/context_manager/history.rs:256-279`

"用户轮边界"的定义（不止是 user message）：

```rust
pub(crate) fn is_user_turn_boundary(item: &ResponseItem) -> bool {
    if matches!(item, ResponseItem::AgentMessage { .. }) {
        return true;
    }
    let ResponseItem::Message { role, content, .. } = item else {
        return false;
    };
    (role == "user" && !is_contextual_user_message_content(content))
        || (role == "assistant" && is_inter_agent_instruction_content(content))
}
```
`codex-rs/core/src/context_manager/history.rs:744-754`

⚠️ **"contextual user message"（系统注入的伪 user 消息）不算轮边界** —— 这就是为什么 Codex 能把 environment/reminder 伪装成 user 消息塞进历史而不破坏轮次语义。

Fork 的切点：`truncate_before_nth_user_message`（`codex-rs/core/src/thread_manager.rs:1762-1792`），mid-turn 时会退到 active turn 的起点，避免 fork 出半截 turn。

---

## 10. 值得注意的坑与缺口

1. **没有 tokenizer**。全部 token 计算是 `len/4`。图片、加密 reasoning 有硬编码魔数补丁。压缩判定主要靠服务端回传的 `TokenUsage`，本地估算只是"最后一次模型输出之后新增的 item"的补丁（`history.rs:317-346`）。

2. **diff 覆盖不全**。`build_settings_update_items` 的 TODO 明写：并非 `build_initial_context` 的每一项都能被 diff 出来（`updates.rs:247-250`）。skills / plugins / token budget context 只在全量注入时出现，中途变化不会 diff 给模型。

3. **两套压缩、两套 rollout 格式、两套 multi-agent 并存**。写分析时必须标默认路径：remote v2 = 默认；`ThreadHistoryMode::Legacy` = 默认（`protocol.rs:698`）。

4. **摘要以 `role: "user"` 塞回历史**，靠字符串前缀 `SUMMARY_PREFIX` 识别（`compact.rs:524-526`）——一个脆弱但有效的 hack。

5. **remote v2 压缩会丢掉全部 assistant/tool 历史**，只留 user/developer/system（≤64k tokens）+ 服务端摘要（`compact_remote_v2.rs:434-456`）。本地压缩则只留 user 消息（≤20k tokens）+ 摘要。两者保留策略**不一致**。

6. **legacy compaction（无 replacement_history）的 resume 会退化**：代码注释承认会"clear reference_context_item，在末尾重注上下文，接受临时的 out-of-distribution prompt shape"（`rollout_reconstruction.rs:347-355`）。

7. **`world_state_baseline` 在 `remove_first_item` / `replace` 时被强制清空**（`history.rs:196, 203`），下一轮必然全量重渲染 world state。

---

## 附：关键文件索引

| 主题 | 文件 |
|---|---|
| Prompt 结构 | `codex-rs/core/src/client_common.rs:17` |
| 历史容器 | `codex-rs/core/src/context_manager/history.rs:38` |
| 归一化 | `codex-rs/core/src/context_manager/normalize.rs` |
| 上下文 diff | `codex-rs/core/src/context_manager/updates.rs:240` |
| 上下文片段（一文件一种） | `codex-rs/core/src/context/*.rs` |
| WorldState（可 diff 的环境状态） | `codex-rs/core/src/context/world_state/mod.rs:208` |
| 全量 initial context 组装 | `codex-rs/core/src/session/mod.rs:3187` |
| 增量注入入口 | `codex-rs/core/src/session/mod.rs:3579` |
| 阈值判定 | `codex-rs/core/src/session/context_window.rs:24` |
| 90% 阈值 | `codex-rs/protocol/src/openai_models.rs:452` |
| turn 主循环 + 压缩触发 | `codex-rs/core/src/session/turn.rs:226, 346, 799, 858, 955` |
| 本地压缩 | `codex-rs/core/src/compact.rs:53, 123, 598` |
| 远程压缩 v2（默认） | `codex-rs/core/src/compact_remote_v2.rs:53, 430` |
| TokenBudget 压缩 | `codex-rs/core/src/compact_token_budget.rs` |
| 压缩窗口状态 | `codex-rs/core/src/state/auto_compact_window.rs` |
| Session 可变状态 | `codex-rs/core/src/state/session.rs:26` |
| Rollout 写盘 | `codex-rs/rollout/src/recorder.rs:1526, 1869` |
| 写盘策略 | `codex-rs/rollout/src/policy.rs:7` |
| Resume/Fork 重建 | `codex-rs/core/src/session/rollout_reconstruction.rs:113` |
| 模型自管上下文工具 | `codex-rs/core/src/tools/handlers/{new_context_window,get_context_remaining}.rs` |
| Token 估算 | `codex-rs/utils/string/src/truncate.rs:4` |
