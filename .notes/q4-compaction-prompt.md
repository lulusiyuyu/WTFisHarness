# Q4：上下文压缩的 prompt 长什么样？（ClaudeCode vs Codex 对比深挖）

> 目标：找到"驱动上下文压缩/摘要"的那段真实 prompt 原文，弄清它要求模型保留/丢弃什么、有没有结构化输出模板、触发阈值、压缩后如何拼回。
> 两个项目都读了真实源码，所有结论指到 `文件:行号`，常量给确切值。

---

## 一、TL;DR（一句话）

- **ClaudeCode 的压缩 prompt 是一篇近 4KB 的"八/九段式结构化摘要说明书"**，强制模型输出 `<analysis>` 草稿 + `<summary>` 九个固定小节（Primary Request / Files & Code / Errors / **All user messages** / **Pending Tasks** / Current Work / **Optional Next Step 带逐字引用**）。它把"别丢的东西"写死成模板。
- **Codex 的压缩 prompt 是一段 7 行的极简"handoff 交接便条"**：`You are performing a CONTEXT CHECKPOINT COMPACTION...`，只列 4 个 bullet（进度/约束/待办/关键数据），要求"简洁"。没有小节模板。
- 两者哲学相反：**ClaudeCode = 重 prompt、模板化、面向"人读得懂的详尽日志"；Codex = 轻 prompt、面向"下一个 LLM 无缝续跑的机器交接"，把复杂度放在代码侧（历史裁剪 + 保留原始 user 消息 + 重注入 initial context）而非 prompt 侧。**
- 阈值：ClaudeCode 触发于 `有效上下文窗口 − 13,000 tokens`（有效窗口 = 上下文窗口 − min(maxOut, 20,000)）；Codex 触发于 `resolved_context_window × 90%`（且有效窗口先按 `× 95%` 折算）。

---

## 二、ClaudeCode（JS/TS）

### 2.1 prompt 原文所在文件

`claudecode-src/src/services/compact/prompt.ts`（374 行）。它导出 3 个"prompt getter"和 2 个"summary 格式化/包装"函数。压缩 prompt 有 **3 个变体**，都由同一套"无工具外壳 + 结构化说明 + 例子"拼成。

#### (A) 无工具外壳（每个变体都套）

`NO_TOOLS_PREAMBLE`（`prompt.ts:19-26`，放在最前）：

```text
CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.

- Do NOT use Read, Bash, Grep, Glob, Edit, Write, or ANY other tool.
- You already have all the context you need in the conversation above.
- Tool calls will be REJECTED and will waste your only turn — you will fail the task.
- Your entire response must be plain text: an <analysis> block followed by a <summary> block.
```

`NO_TOOLS_TRAILER`（`prompt.ts:269-272`，放在最后再强调一次）：

```text
REMINDER: Do NOT call any tools. Respond with plain text only — an <analysis>
block followed by a <summary> block. Tool calls will be rejected and you will fail the task.
```

> 源码里 `prompt.ts:12-18` 的注释解释了为什么要"首尾双重强调不许调工具"：压缩走的是 **cache-sharing fork** 路径（继承父会话完整工具集以命中 prompt cache），在 Sonnet 4.6+ 自适应思考模型上，模型有时会无视弱提示去调工具；配合 `maxTurns: 1`，一次被拒的工具调用 = 无文本输出 = 掉进 streaming fallback（4.6 上 2.79%，4.5 上仅 0.01%）。所以把禁令放最前面并写明"会被拒 + 浪费你唯一的一轮"。**这是一条 secret sauce：prompt 结构是被具体模型行为逼出来的。**

#### (B) `<analysis>` 草稿说明（保留/丢弃的核心）

`DETAILED_ANALYSIS_INSTRUCTION_BASE`（`prompt.ts:31-44`）：

```text
Before providing your final summary, wrap your analysis in <analysis> tags to
organize your thoughts and ensure you've covered all necessary points. In your
analysis process:

1. Chronologically analyze each message and section of the conversation. For
   each section thoroughly identify:
   - The user's explicit requests and intents
   - Your approach to addressing the user's requests
   - Key decisions, technical concepts and code patterns
   - Specific details like:
     - file names
     - full code snippets
     - function signatures
     - file edits
   - Errors that you ran into and how you fixed them
   - Pay special attention to specific user feedback that you received,
     especially if the user told you to do something differently.
2. Double-check for technical accuracy and completeness, addressing each
   required element thoroughly.
```

（`PARTIAL` 变体 `prompt.ts:46-59` 几乎相同，只把 "each message and section of the conversation" 换成 "the recent messages"。）

#### (C) 主 prompt：`BASE_COMPACT_PROMPT`（九段式模板，`prompt.ts:61-143`）

这是完整原文（去掉了内嵌的 `${DETAILED_ANALYSIS_INSTRUCTION_BASE}` 展开，见上）：

```text
Your task is to create a detailed summary of the conversation so far, paying
close attention to the user's explicit requests and your previous actions.
This summary should be thorough in capturing technical details, code patterns,
and architectural decisions that would be essential for continuing development
work without losing context.

<analysis 说明，见上文 (B)>

Your summary should include the following sections:

1. Primary Request and Intent: Capture all of the user's explicit requests and intents in detail
2. Key Technical Concepts: List all important technical concepts, technologies, and frameworks discussed.
3. Files and Code Sections: Enumerate specific files and code sections examined, modified, or created.
   Pay special attention to the most recent messages and include full code snippets where applicable
   and include a summary of why this file read or edit is important.
4. Errors and fixes: List all errors that you ran into, and how you fixed them. Pay special attention
   to specific user feedback that you received, especially if the user told you to do something differently.
5. Problem Solving: Document problems solved and any ongoing troubleshooting efforts.
6. All user messages: List ALL user messages that are not tool results. These are critical for
   understanding the users' feedback and changing intent.
7. Pending Tasks: Outline any pending tasks that you have explicitly been asked to work on.
8. Current Work: Describe in detail precisely what was being worked on immediately before this summary
   request, paying special attention to the most recent messages from both user and assistant. Include
   file names and code snippets where applicable.
9. Optional Next Step: List the next step that you will take that is related to the most recent work you
   were doing. IMPORTANT: ensure that this step is DIRECTLY in line with the user's most recent explicit
   requests, and the task you were working on immediately before this summary request. If your last task
   was concluded, then only list next steps if they are explicitly in line with the users request. Do not
   start on tangential requests or really old requests that were already completed without confirming with
   the user first.
   If there is a next step, include direct quotes from the most recent conversation showing exactly what
   task you were working on and where you left off. This should be verbatim to ensure there's no drift in
   task interpretation.

Here's an example of how your output should be structured:
<example> ... <analysis>...</analysis> <summary>1. ... 9. ...</summary> </example>

Please provide your summary based on the conversation so far, following this structure and ensuring
precision and thoroughness in your response.

There may be additional summarization instructions provided in the included context. If so, remember to
follow these instructions when creating the above summary. Examples of instructions include:
<example>## Compact Instructions ... focus on typescript code changes ...</example>
<example># Summary instructions ... focus on test output and code changes. Include file reads verbatim.</example>
```

**它明确要求保留的（"secret sauce"）：**
- **第 6 节 "All user messages"** — 强调 "List ALL user messages that are not tool results. These are critical for understanding the users' feedback and changing intent."（保留全部原始用户意图，防漂移）
- **第 7 节 Pending Tasks** — 未完成任务
- **第 9 节 Optional Next Step** 里两条硬约束：(1) 下一步必须"DIRECTLY in line with the user's most recent explicit requests"、不许跑题去做旧的/已完成的任务；(2) **必须包含 verbatim（逐字）引用** "to ensure there's no drift in task interpretation"（防止对任务的解释漂移）。
- **第 3 节 Files and Code Sections** — file names、full code snippets、function signatures、file edits，且"为什么这个文件重要"。
- **第 4 节** 特别强调用户纠错反馈（"especially if the user told you to do something differently"）。

**它明确丢弃/不需要的：** 图片、文档（在代码里被 `stripImagesFromMessages` 换成 `[image]`/`[document]`，见下）；`<analysis>` 草稿本身（写完就被 `formatCompactSummary` 剥掉，`prompt.ts:314-319`，"drafting scratchpad ... has no informational value once the summary is written"）。

#### (D) 另外两个变体（局部压缩）

- `PARTIAL_COMPACT_PROMPT`（`prompt.ts:145-204`）：只摘要 pivot 之后的 RECENT 消息，"earlier messages are being kept intact and do NOT need to be summarized"。九节结构同上。
- `PARTIAL_COMPACT_UP_TO_PROMPT`（`prompt.ts:208-267`）：摘要放在会话开头、后面接更新的消息（模型看不到后续），第 8/9 节改成 "Work Completed" / "Context for Continuing Work"。

拼装函数 `getCompactPrompt`（`prompt.ts:293`）/ `getPartialCompactPrompt`（`prompt.ts:274`）：`NO_TOOLS_PREAMBLE + 模板 + (可选 Additional Instructions) + NO_TOOLS_TRAILER`。用户/hook 自定义指令通过 `customInstructions` 追加。

### 2.2 摘要如何格式化 & 拼回上下文

`formatCompactSummary`（`prompt.ts:311-335`）：删掉 `<analysis>...</analysis>`，把 `<summary>...</summary>` 替换成 `Summary:\n...`。

`getCompactUserSummaryMessage`（`prompt.ts:337-374`）把摘要包成一条 **user 消息**，前缀原文：

```text
This session is being continued from a previous conversation that ran out of context.
The summary below covers the earlier portion of the conversation.

<formatted summary>
```

后面按条件追加：
- 有 transcript 路径时（`prompt.ts:350`）：`If you need specific details from before compaction (like exact code snippets, error messages, or content you generated), read the full transcript at: <path>` — **secret sauce：摘要有损，但留了一根"回原始 transcript 取证"的指针。**
- `recentMessagesPreserved` 时：`Recent messages are preserved verbatim.`
- `suppressFollowUpQuestions`（autocompact 默认 true，`prompt.ts:358-359`）：`Continue the conversation from where it left off without asking the user any further questions. Resume directly — do not acknowledge the summary, do not recap ... Pick up the last task as if the break never happened.`

### 2.3 触发阈值（确切常量，`autoCompact.ts`）

| 常量 | 值 | 行号 | 含义 |
|---|---|---|---|
| `MAX_OUTPUT_TOKENS_FOR_SUMMARY` | **20,000** | `autoCompact.ts:30` | 为摘要输出预留（注释：compact summary 输出 p99.99 = 17,387 tokens） |
| `AUTOCOMPACT_BUFFER_TOKENS` | **13,000** | `autoCompact.ts:62` | 触发缓冲 |
| `WARNING_THRESHOLD_BUFFER_TOKENS` | **20,000** | `autoCompact.ts:63` | 警告线缓冲 |
| `ERROR_THRESHOLD_BUFFER_TOKENS` | **20,000** | `autoCompact.ts:64` | 错误线缓冲 |
| `MANUAL_COMPACT_BUFFER_TOKENS` | **3,000** | `autoCompact.ts:65` | 阻断线缓冲 |
| `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` | **3** | `autoCompact.ts:70` | 熔断器（注释：曾有 1,279 个会话连续失败 50+ 次，浪费 ~250K API 调用/天） |

计算链：
- `getEffectiveContextWindowSize(model)` = `contextWindow − min(getMaxOutputTokensForModel(model), 20_000)`（`autoCompact.ts:33-49`）。可被 env `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 压小。
- `getAutoCompactThreshold(model)` = `effectiveContextWindow − 13_000`（`autoCompact.ts:72-91`）。env `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 可按百分比覆盖。
- **触发条件**：`shouldAutoCompact`（`autoCompact.ts:160-239`）→ `tokenCountWithEstimation(messages) − snipTokensFreed >= autoCompactThreshold`。
- **阻断线（blocking limit）**：`effectiveContextWindow − 3_000`（`autoCompact.ts:122-136`），超了直接报 `PROMPT_TOO_LONG_ERROR_MESSAGE`（`query.ts:640-648`）。

### 2.4 压缩后如何拼回（`compact.ts`）

重注入预算常量：

| 常量 | 值 | 行号 |
|---|---|---|
| `POST_COMPACT_MAX_FILES_TO_RESTORE` | **5** | `compact.ts:122` |
| `POST_COMPACT_TOKEN_BUDGET` | **50,000** | `compact.ts:123` |
| `POST_COMPACT_MAX_TOKENS_PER_FILE` | **5,000** | `compact.ts:124` |
| `POST_COMPACT_MAX_TOKENS_PER_SKILL` | **5,000** | `compact.ts:129` |
| `POST_COMPACT_SKILLS_TOKEN_BUDGET` | **25,000** | `compact.ts:130` |
| `MAX_COMPACT_STREAMING_RETRIES` | **2** | `compact.ts:131` |
| `MAX_PTL_RETRIES` | **3** | `compact.ts:227` |
| `COMPACT_MAX_OUTPUT_TOKENS` | **20,000** | `utils/context.ts:12` |

拼回顺序 `buildPostCompactMessages`（`compact.ts:330-338`）：
```
[boundaryMarker, ...summaryMessages, ...messagesToKeep, ...attachments, ...hookResults]
```

`compactConversation`（`compact.ts:387-763`）主流程：
1. `stripImagesFromMessages`（`compact.ts:145-200`）：把 image/document 块换成 `[image]`/`[document]` 文本标记（否则压缩请求自身可能撞 prompt-too-long）。
2. 跑 PreCompact hook → 调模型生成摘要（forked agent，复用 prompt cache）。
3. 若压缩请求自身 PTL：`truncateHeadForPTLRetry`（`compact.ts:243-291`）丢最老的 API-round 组，最多重试 3 次。
4. 清 `readFileState`，然后 **重注入**（secret sauce）：
   - `createPostCompactFileAttachments`：重读最近的 **最多 5 个文件**（每文件 ≤5K token，总预算 50K）— 让模型压缩后手里仍有最近文件的真实内容。
   - plan / plan mode 附件、被用过的 skill 附件、deferred tools delta、MCP instructions delta、SessionStart hook 输出。
5. 造 `boundaryMarker`（含 `preCompactTokenCount`、`preCompactDiscoveredTools`）。
6. `summaryMessages` = 一条 `isCompactSummary` 的 user 消息（内容 = `getCompactUserSummaryMessage(summary, ..., transcriptPath)`）。

主循环里的应用（`query.ts:454-535`）：`autocompact` 返回 `compactionResult` → `buildPostCompactMessages` → yield 出去 → **`messagesForQuery = postCompactMessages`**（整段替换后继续当前 query）。

### 2.5 微压缩（micro-compaction，另一条更轻的路径，`microCompact.ts`）

不是"摘要"，而是**只清空老的 tool_result 内容以保住 prompt cache**：
- 标记常量 `TIME_BASED_MC_CLEARED_MESSAGE = '[Old tool result content cleared]'`（`microCompact.ts:36`）。
- 只对 `COMPACTABLE_TOOLS`（`microCompact.ts:41-50`：Read / shell / Grep / Glob / WebSearch / WebFetch / Edit / Write）的结果动手。
- 在主循环里跑在 autocompact **之前**：`query.ts:396`（snip）→ `query.ts:412-426`（microcompact）→ `query.ts:454`（autocompact）。三者不互斥。

---

## 三、Codex（Rust）

### 3.1 prompt 原文所在文件

真正生效的压缩 prompt 是模板文件 `codex-src/codex-rs/prompts/templates/compact/prompt.md`，由 `codex-rs/prompts/src/compact.rs:1` 用 `include_str!` 载入为常量 `SUMMARIZATION_PROMPT`：

```rust
// prompts/src/compact.rs
pub const SUMMARIZATION_PROMPT: &str = include_str!("../templates/compact/prompt.md");
pub const SUMMARY_PREFIX: &str    = include_str!("../templates/compact/summary_prefix.md");
```

#### (A) `SUMMARIZATION_PROMPT` 完整原文（`prompts/templates/compact/prompt.md`，全文就这么短）

```text
You are performing a CONTEXT CHECKPOINT COMPACTION. Create a handoff summary for another LLM that will resume the task.

Include:
- Current progress and key decisions made
- Important context, constraints, or user preferences
- What remains to be done (clear next steps)
- Any critical data, examples, or references needed to continue

Be concise, structured, and focused on helping the next LLM seamlessly continue the work.
```

**它要求保留的：** 当前进度 & 关键决策、重要上下文/约束/**用户偏好**、剩余待办（clear next steps）、继续所需的关键数据/例子/引用。
**它要求的风格：** 简洁（concise）、结构化（structured）、面向"下一个 LLM 无缝续跑"。
**没有的：** 固定分节模板、`<analysis>` 草稿、逐字引用要求、"列出所有 user 消息"这类硬约束（这些在 Codex 里由**代码**兜底，见 3.4）。

#### (B) `SUMMARY_PREFIX` 完整原文（`prompts/templates/compact/summary_prefix.md`）

```text
Another language model started to solve this problem and produced a summary of its thinking process. You also have access to the state of the tools that were used by that language model. Use this to build on the work that has already been done and avoid duplicating work. Here is the summary produced by the other language model, use the information in this summary to assist with your own analysis:
```

这段不是发给"压缩者"，而是**压缩完成后拼进新历史的前缀**：把摘要包装成"另一个模型的思考摘要 + 你还能看到它用过的工具状态，用它避免重复劳动"。措辞刻意把压缩塑造成**模型间交接**而非"你自己的记忆被截断"。

> 坑（recon-cx §6 已警告）：`codex-rs/core/*.md`（`gpt_5_codex_prompt.md` 等）是死文件，跟压缩无关。压缩 prompt 只有上面这两个 `.md`。

### 3.2 prompt 如何被使用（`core/src/compact.rs`）

`run_inline_auto_compact_task`（`compact.rs:91-121`）：

```rust
let prompt = turn_context.config.compact_prompt
    .as_deref()
    .unwrap_or(SUMMARIZATION_PROMPT)      // 可被 config.compact_prompt 覆盖
    .to_string();
let input = vec![UserInput::Text { text: prompt, text_elements: Vec::new() }];
```

即 **把 `SUMMARIZATION_PROMPT` 当成一条合成的 user 消息追加到历史尾部**，然后正常跑一个模型 turn（`run_compact_task_inner_impl`，`compact.rs:220-377`），模型吐出的最后一条 assistant 消息就是摘要 `summary_suffix`（`compact.rs:324`）。

手动 `/compact`：`run_compact_task`（`compact.rs:123-147`），`trigger = Manual`、`reason = UserRequested`、`phase = StandaloneTurn`、`InitialContextInjection::DoNotInject`。

关键常量：`COMPACT_USER_MESSAGE_MAX_TOKENS = 20_000`（`compact.rs:53`）。

### 3.3 触发阈值（确切常量）

Codex 的"上下文窗口"经过两层折算：

1. **有效窗口 = 95%**：`effective_context_window_percent: 95`（`models-manager/src/model_info.rs:155`）。`turn_context.model_context_window()`（`session/turn_context.rs:192-201`）= `resolved_context_window × 95 / 100`。
2. **自动压缩线 = 90%**：`ModelInfo::auto_compact_token_limit()`（`protocol/src/openai_models.rs:452-464`）：

```rust
pub fn auto_compact_token_limit(&self) -> Option<i64> {
    let context_limit = self.resolved_context_window()
        .map(|context_window| (context_window * 9) / 10);   // 90%
    let config_limit = self.auto_compact_token_limit;        // models.json 里通常是 null
    if let Some(context_limit) = context_limit {
        return Some(config_limit.map_or(context_limit,
            |limit| std::cmp::min(limit, context_limit)));    // 取两者较小
    }
    config_limit
}
```

context_window 实际值（`models-manager/models.json`）：`gpt-5.6-*` = **372,000**；`gpt-5.2 / 5.4 / 5.5 / codex-auto-review` = **272,000**；`auto_compact_token_limit` 字段基本都是 `null`（→ 走 90% 公式）。fallback 模型 = 272,000（`model_info.rs:151-153`）。

**触发判定**：`context_window_token_status`（`session/context_window.rs:24-108`）算出 `token_limit_reached`（`context_window.rs:73-77`）= `auto_compact_scope_tokens >= auto_compact_scope_limit` **或** `active_context_tokens >= full_context_window_limit`。

两种计量口径 `AutoCompactTokenLimitScope`（`context_window.rs:32-60`）：
- `Total`：整段 active context 计入 90% 线。
- `BodyAfterPrefix`：只算"prefill 基线之后新增的 body"（`active_context_tokens − prefill_input_tokens`），把系统 prompt/工具等固定前缀排除在压缩预算外（配 `state/auto_compact_window.rs` 的窗口机制）。

### 3.4 触发点（`core/src/session/turn.rs`）——三处

1. **Pre-turn（采样前）**：`run_pre_sampling_compact`（`turn.rs:799-823`）→ 若 `token_limit_reached` 就 `run_auto_compact(..., DoNotInject, ContextLimit, PreTurn)`。
2. **Mid-turn（turn 循环内）**：`turn.rs:348-372`，条件 `needs_follow_up && (take_new_context_window_request() || token_limit_reached)` → `run_auto_compact(..., BeforeLastUserMessage(world_state), ContextLimit, MidTurn)`，然后 `continue` 回循环。注释（`turn.rs:346`）："as long as compaction works well in getting us way below the token limit, we shouldn't worry about being in an infinite loop."
3. **换模型时**：`maybe_run_previous_model_inline_compact`（`turn.rs:860-947`）——comp_hash 变了（`CompHashChanged`）或降级到更小上下文窗口的模型（`ModelDownshift`）时，用**旧模型**先压一遍。

`run_auto_compact`（`turn.rs:955-1030`）按 feature 分派：`Feature::TokenBudget` → `compact_token_budget`（跳过模型摘要，直接开新窗口）；OpenAI 后端 → 远程压缩 `compact_remote` / `compact_remote_v2`；否则 → 本地 `run_inline_auto_compact_task`。`reason ∈ {ContextLimit, CompHashChanged, ModelDownshift, UserRequested}`，`phase ∈ {PreTurn, MidTurn, StandaloneTurn}`。

### 3.5 压缩后如何拼回（Codex 的 secret sauce 全在代码里）

`run_compact_task_inner_impl`（`compact.rs:322-368`）：

1. `summary_text = format!("{SUMMARY_PREFIX}\n{summary_suffix}")`（`compact.rs:325`）——摘要前缀 + 模型输出的摘要。
2. `collect_user_messages`（`compact.rs:499-522`）：从原历史里**捞出所有真实 user 消息**（排除已是摘要的），保留其 `internal_chat_message_metadata_passthrough`。
3. `build_compacted_history` / `build_compacted_history_with_limit`（`compact.rs:585-659`）拼新历史：
   - 从**最新往回**选 user 消息，累计不超过 `COMPACT_USER_MESSAGE_MAX_TOKENS = 20,000`；超了就 `truncate_text` 截断最后一条。
   - 顺序：`[initial_context] + [选中的近期真实 user 消息] + [summary_text 作为一条 user 消息]`。
   - **即：Codex 压缩后仍逐字保留最近 20K token 的原始 user 消息**（不是靠 prompt 让模型"列出所有 user 消息"，而是代码硬塞回去）——对应 ClaudeCode prompt 第 6 节 "All user messages" 的目标，但实现方式相反。
4. `InitialContextInjection`（`compact.rs:64-85`）：
   - `DoNotInject`（pre-turn/manual）：清掉 initial context，下个正常 turn 会完整重注入。
   - `BeforeLastUserMessage(world_state)`（mid-turn）：把 initial context 插到"最后一条真实 user 消息之前"（`insert_initial_context_before_last_real_user_or_summary`，`compact.rs:538-583`），因为模型被训练成"mid-turn 压缩后摘要应是历史最后一项"。
5. `advance_auto_compact_window`（`compact.rs:334`）推进压缩窗口号，`replace_compacted_history`（`compact.rs:360-367`）整体替换历史，`recompute_token_usage`（`compact.rs:368`）重算 token。
6. 发一条 Warning 事件给用户（`compact.rs:372-375`）：`Heads up: Long threads and multiple compactions can cause the model to be less accurate. Start a new thread when possible to keep threads small and targeted.`

**压缩中撞窗口**：`ContextWindowExceeded` 时 `history.remove_first_item()`（`compact.rs:284-293`）——从**头部**删最老项以保住 cache 前缀、保留近期消息，重试。

**Token-budget 变体**（`compact_token_budget.rs`）：`Feature::TokenBudget` 开启时，压缩**完全跳过模型摘要**，只 `start_new_context_window`（开一个干净窗口），但仍走 pre/post compact hook 生命周期（`compact_token_budget.rs:64-91`）。

---

## 四、对比：两者的取舍差异，为什么

| 维度 | ClaudeCode | Codex |
|---|---|---|
| prompt 篇幅 | ~4KB，九段式模板 + `<analysis>` 草稿 + 例子 + 首尾禁工具 | ~7 行 bullet 便条 |
| 输出模板 | **强结构**：9 个固定小节（`prompt.ts:66-77`） | 无小节，只要"concise, structured" |
| "保留全部 user 消息" | 靠 **prompt**（第 6 节 "List ALL user messages"） | 靠 **代码**（`collect_user_messages` + 20K 预算逐字塞回，`compact.rs:499/598`） |
| 防意图漂移 | prompt 硬约束：Next Step 必须 **verbatim quotes**、不许跑题（`prompt.ts:76-77`） | 代码保留原始 user 消息 + `SUMMARY_PREFIX` 措辞"避免重复劳动" |
| 文件/代码保留 | prompt 要求 full code snippets + 压缩后**重读最多 5 个文件**（≤5K/文件，`compact.ts:122-124`） | prompt 泛泛要"critical data/references"；文件靠下一 turn 重注入 initial context |
| 摘要在历史中的角色 | 一条 user 消息，前缀 "This session is being continued..."，附 transcript 回溯路径（`prompt.ts:345-351`） | 一条 user 消息，前缀 `SUMMARY_PREFIX`（"another language model 的摘要"），无 transcript 指针 |
| 触发线 | 有效窗口(窗口−min(out,20K)) − **13K** | `resolved_context_window × 90%`（有效窗口先 ×95%） |
| 摘要输出预留 | 20,000 tokens（p99.99=17,387） | — |
| 压缩请求自身 PTL | `truncateHeadForPTLRetry` 丢最老 API-round，≤3 次（`compact.ts:243`） | 压缩中 `ContextWindowExceeded` → `remove_first_item()` 循环（`compact.rs:290`） |
| 熔断/退化 | 连续失败 3 次熔断（`autoCompact.ts:70`） | Token-budget 模式直接跳过摘要开新窗口（`compact_token_budget.rs`） |
| 轻量层 | micro-compaction 只清 tool_result（`[Old tool result content cleared]`） | `BodyAfterPrefix` scope 把固定前缀排除出压缩预算 |
| 覆盖点 | hook `customInstructions`、env override 一堆 | `config.compact_prompt` 覆盖整段 prompt、models.json 服务端下发 |
| 远程压缩 | 无（都在本地 forked agent） | `compact_remote` / `compact_remote_v2`（OpenAI 后端服务端压缩） |

**为什么取舍不同（分析）：**

1. **责任放哪：prompt vs 代码。** ClaudeCode 相信"把要求写清楚，让模型产出人类可读的详尽日志"——摘要本身要能被人 review、能覆盖 `--resume`。所以九段模板、逐字引用、full code snippets 全写进 prompt。Codex 反过来：**关键不变量（原始 user 消息、initial context、文件）由 Rust 代码保证**，prompt 只负责"把中间推理压成交接便条"，因此 prompt 可以极短。这也更抗"模型不听话"——代码兜底不会漏。

2. **面向对象不同。** ClaudeCode 的摘要面向"同一个 assistant 续写 + 人类可读"；措辞是"你的会话没上下文了，这是前半段摘要"。Codex 的 `SUMMARY_PREFIX` 明确把它塑造成"**另一个** LLM 的思考摘要 + 你还能看到工具状态"——是 model-to-model handoff，弱化"我的记忆被删了"的连续性错觉，强调"别重复劳动"。

3. **防漂移手段互补。** 二者都盯着"别丢用户原始意图/未完成任务"这个核心：ClaudeCode 用 prompt（第 6/7/9 节 + verbatim 引用），Codex 用代码（保留最近 20K token 原始 user 消息 + DoNotInject 后完整重注入 world_state）。ClaudeCode 额外留了"回原始 transcript 取证"的指针作为有损兜底。

4. **触发线的保守度。** ClaudeCode 用"减固定缓冲"（−13K 触发、−3K 阻断、−20K 预留输出），把摘要输出空间也算进去，非常防御性（还带 3 次熔断，是被真实事故 250K 无效调用/天逼出来的）。Codex 用简单的百分比（95% 有效窗口 / 90% 触发），更依赖模型/服务端能"压到远低于阈值"（`turn.rs:346` 注释直言靠这个避免死循环）。

5. **可插拔性。** Codex 把整段 prompt 做成可被 `config.compact_prompt` 或 models.json 服务端下发覆盖的字符串常量（`compact.rs:98-102`），且有远程压缩与 token-budget（无 LLM）两条退化路径；ClaudeCode 的可变点集中在 hook customInstructions + 一堆 env override，prompt 主体是硬编码模板。

---

## 五、可直接内化/借鉴的点（secret sauce 清单）

1. **"防意图漂移"最值钱**：ClaudeCode 的"Next Step 必须逐字引用最近对话 + 保留所有原始 user 消息 + 不许跑题旧任务"，是压缩里最容易翻车的地方——把它写进模板或用代码强制保留。
2. **prompt 结构会被具体模型行为逼出来**：ClaudeCode 首尾双重"禁止调工具"是因为某些模型在 fork+maxTurns=1 下会浪费唯一一轮（4.6 上 2.79%）。压缩这种 side-query 要显式约束输出形态。
3. **有损压缩留一根"回原始取证"的指针**（transcript path）——摘要不确定时能回查。
4. **代码兜底关键不变量优于纯 prompt**：Codex 用 `collect_user_messages` + 20K 预算把原始 user 消息逐字塞回，比"求模型别漏"更可靠。
5. **区分"摘要"和"清 tool_result"两档**：ClaudeCode 的 micro-compaction（`[Old tool result content cleared]`，只动 8 类工具的结果、保 prompt cache）是比全量摘要便宜得多的第一道防线。
6. **压缩请求自身可能 PTL**：两边都有专门处理（丢最老 API-round / `remove_first_item`），且从**头部**删以保住 cache 前缀。
7. **压缩后重注入"最近文件真实内容"**（ClaudeCode 最多 5 个、每个 ≤5K）——摘要说"我读过 foo.rs"没用，把文件当前内容塞回去才让模型能继续改。
8. **压缩阈值要给"摘要输出本身"留空间**（ClaudeCode 预留 20K，基于 p99.99=17,387 的真实分布）。
9. **熔断器**：连续压缩失败要停（ClaudeCode 3 次），否则不可恢复的超长会话会无限烧 API。

---

## 六、关键文件:行号索引

**ClaudeCode**
- prompt 原文：`claudecode-src/src/services/compact/prompt.ts:19`(禁工具前言) / `:31`(analysis) / `:61`(BASE 九段) / `:145`(PARTIAL) / `:208`(UP_TO) / `:269`(trailer) / `:311`(formatCompactSummary) / `:337`(getCompactUserSummaryMessage)
- 阈值：`claudecode-src/src/services/compact/autoCompact.ts:30/62/63/64/65/70`，`getEffectiveContextWindowSize:33`，`getAutoCompactThreshold:72`，`shouldAutoCompact:160`
- 拼回：`claudecode-src/src/services/compact/compact.ts:122-131`(常量) / `:145`(stripImages) / `:243`(truncateHeadForPTLRetry) / `:330`(buildPostCompactMessages) / `:387`(compactConversation) / `:532`(重读文件) / `:772`(partialCompactConversation)
- micro：`claudecode-src/src/services/compact/microCompact.ts:36/41`
- 主循环应用：`claudecode-src/src/query.ts:396`(snip)/`:412`(micro)/`:454`(autocompact)/`:528-535`(替换)

**Codex**
- prompt 原文：`codex-src/codex-rs/prompts/templates/compact/prompt.md`（SUMMARIZATION_PROMPT 全文）/ `.../compact/summary_prefix.md`（SUMMARY_PREFIX 全文）
- 载入：`codex-src/codex-rs/prompts/src/compact.rs:1-2`
- 使用/拼回：`codex-src/codex-rs/core/src/compact.rs:53`(20K 常量)/`:91`(auto)/`:123`(manual)/`:284`(PTL 时删头)/`:325`(summary_text)/`:499`(collect_user_messages)/`:538`(insert initial context)/`:585`(build_compacted_history)
- 阈值：`codex-src/codex-rs/protocol/src/openai_models.rs:452`(auto_compact_token_limit 90%)，`models-manager/src/model_info.rs:151-155`(272000 / 95%)，`core/src/session/turn_context.rs:192`(effective window)，`core/src/session/context_window.rs:24-108`(token_limit_reached)
- 触发：`core/src/session/turn.rs:348`(mid-turn)/`:799`(pre-turn)/`:860`(换模型)/`:955`(run_auto_compact 分派)
- token-budget 退化：`core/src/compact_token_budget.rs:48-91`
- 窗口机制：`core/src/state/auto_compact_window.rs`
