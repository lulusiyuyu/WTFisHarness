# Codex (OpenAI, Rust) — 侦察地图

仓库根：`/home/lsy/project_set/playground/WTFisHarness/codex-src`
所有路径以仓库根为基准；绝对路径 = `/home/lsy/project_set/playground/WTFisHarness/codex-src/<path>`

---

## 0. 顶层结构（组织逻辑）

```
codex-src/
├── README.md            # 面向用户的安装/使用说明，架构信息极少
├── AGENTS.md            # 22KB！给 agent（也给人）的仓库贡献规范，值得读
├── docs/                # 用户文档：sandbox.md / config.md / execpolicy.md / agents_md.md / skills.md
├── codex-cli/           # npm 包装壳（bin/codex.js 只是下载/转发到 Rust 二进制），无逻辑
├── sdk/                 # typescript / python / python-runtime SDK（外部集成用，非核心）
├── codex-rs/            # ★ 全部真实逻辑都在这里（Cargo workspace，~100 个 crate）
├── scripts/ tools/ bazel/ third_party/   # 构建/CI
└── .codex/skills/       # 仓库自带的 skill 样例（给 Codex 自己用的）
```

构建系统是**双份的**：Cargo（`codex-rs/Cargo.toml`，workspace members 列表在第 1-90 行左右）+ Bazel（`BUILD.bazel` / `MODULE.bazel` / `defs.bzl`）。改代码时通常只需要关心 Cargo。

### codex-rs crate 分层（约 100 个 crate，按职责分组）

| 组 | crate | 作用 |
|---|---|---|
| **入口** | `cli`, `tui`, `exec`, `app-server`, `mcp-server`, `arg0` | 各种进程入口 |
| **★内核** | `core` | Session / 主循环 / 工具 / 压缩 / 审批，占全仓 80% 的关键逻辑 |
| **协议** | `protocol`, `app-server-protocol`, `exec-server-protocol`, `code-mode-protocol` | Op/Event/SandboxPolicy 等类型定义 |
| **模型** | `client`(在 core 里), `model-provider`, `model-provider-info`, `models-manager`, `codex-api`, `ollama`, `lmstudio` | 模型接入、模型元数据 |
| **提示词** | `prompts`, `models-manager/prompt.md` | 见 §6 |
| **沙箱** | `sandboxing`, `linux-sandbox`, `windows-sandbox-rs`, `bwrap`, `execpolicy`, `exec-server` | 见 §4 |
| **持久化** | `rollout`, `state`, `thread-store`, `message-history`, `memories` | 见 §7 |
| **扩展** | `mcp-server`, `codex-mcp`, `rmcp-client`, `skills`, `hooks`, `plugin`, `core-plugins`, `ext/*` | MCP / skills / hooks / 插件 |
| **周边** | `login`, `chatgpt`, `cloud-tasks`, `feedback`, `otel`, `analytics`, `file-search`, `apply-patch` | 认证、云、遥测、工具库 |

`ext/` 子目录（`ext/goal`, `ext/guardian`, `ext/memories`, `ext/web-search`, `ext/image-generation`, `ext/skills`, `ext/mcp`, `ext/items`）是"扩展 API"实现的能力模块，通过 `ext/extension-api` 挂到 core 上。

---

## 1. 程序入口

| 入口 | 文件 | 说明 |
|---|---|---|
| **主 CLI** | `codex-rs/cli/src/main.rs:956` (`fn main`) → `cli_main()` @ `:963` | multitool，`clap` 解析 |
| 子命令枚举 | `codex-rs/cli/src/main.rs:124` (`enum Subcommand`) | `exec / review / login / mcp / mcp-server / app-server / app / plugin / doctor / sandbox / debug / execpolicy / apply / resume / archive / fork / cloud / features …` |
| 默认（无子命令） | `cli/src/main.rs:988` → `run_interactive_tui()` | 直接 `codex` 就进 TUI |
| **arg0 分发** | `codex-rs/arg0/src/lib.rs` (`arg0_dispatch_or_else`) | 同一个二进制按 argv[0] 变身成 `codex-linux-sandbox` 等；main 的第一件事就是它 |
| **TUI** | `codex-rs/tui/src/main.rs:50`；实际 app 在 `tui/src/app.rs` / `tui/src/chatwidget.rs` | 交互式终端 UI |
| **非交互 exec** | `codex-rs/exec/src/main.rs:28`，逻辑在 `exec/src/lib.rs` | `codex exec "..."`，headless |
| **app-server** | `codex-rs/app-server/src/` | JSON-RPC 服务，供 IDE/桌面端使用（`request_processors/thread_processor.rs` 是核心） |
| **mcp-server** | `codex-rs/mcp-server/src/` | 把 Codex 自己暴露成一个 MCP server |
| **npm 壳** | `codex-cli/bin/codex.js` | 只做二进制分发，无逻辑 |

---

## 2. agent 主循环 ★

**三层循环，从外到内：**

1. **Op 提交循环（事件泵）**
   `codex-rs/core/src/session/handlers.rs:714` — `async fn submission_loop(...)`
   `:721` `while let Ok(sub) = rx_sub.recv().await`，`:725` `match sub.op { … }` 分发 `Op::UserInput / Op::Interrupt / …`。
   对外句柄是 `codex-rs/core/src/codex_thread.rs`（`CodexThread::submit()` @ `:202`，`next_event()` @ `:420`）—— 典型的 submission queue / event queue 双通道设计。

2. **Task 循环（一个用户任务 = 多个 turn）**
   `codex-rs/core/src/tasks/mod.rs`（`trait SessionTask`，924 行）
   - `codex-rs/core/src/tasks/regular.rs:73` 的 `loop {}` —— 调 `run_turn`，若 `input_queue` 里还有排队输入就再转一圈（用户中途插话）。
   - 其他 task 种类：`tasks/compact.rs`（压缩任务）、`tasks/review.rs`（review 模式）、`tasks/user_shell.rs`。

3. **★ Turn 循环（真正的 agent loop：调模型 → 跑工具 → 再调模型）**
   **`codex-rs/core/src/session/turn.rs:143` — `pub(crate) async fn run_turn(...)`**
   - `:226` `loop {}` ← **这就是 agent 主循环**
   - `:1113 run_sampling_request()` + `:1144 loop {}`（重试循环）
   - `:1940 try_run_sampling_request()`，`:2003` `loop {}` 消费模型流事件
   - `:1218 built_tools()` —— 每个 turn 重新算一遍可见工具集

**流式响应消费**：`codex-rs/core/src/client.rs:1774` `ModelClient::stream()`；两条路径 `stream_responses_api()` @ `:1395`（HTTP SSE）与 `stream_responses_websocket()` @ `:1523`（WS，新模型 `prefer_websockets`）。请求 payload 结构 `Prompt` 在 `core/src/client_common.rs:18`。

---

## 3. 工具（tools）定义在哪

**两个 crate 分工：**

- `codex-rs/tools/`（crate `codex_tools`）= **工具的类型/schema 层**（不含业务）
  - `tools/src/tool_spec.rs` — `ToolSpec`（发给模型的定义）
  - `tools/src/tool_definition.rs`, `tools/src/json_schema.rs` — JSON Schema 生成
  - `tools/src/tool_call.rs`, `tool_payload.rs`, `tool_output.rs` — 调用/结果类型
  - `tools/src/mcp_tool.rs`, `dynamic_tool.rs`, `tool_search.rs`, `code_mode.rs`

- `codex-rs/core/src/tools/` = **注册 + 路由 + 执行**
  - **`core/src/tools/spec_plan.rs:159` `build_tool_router()`** ← **想知道"这个 turn 模型能看到哪些工具"从这里看**（`:170 build_tool_specs_and_registry`，`:234 build_model_visible_specs_and_registry`）。文件开头的 `use crate::tools::handlers::*` 就是全部内置工具的清单。
  - `core/src/tools/registry.rs:322` `struct ToolRegistry`（name → `Arc<dyn CoreToolRuntime>`）
  - `core/src/tools/router.rs:35` `ToolRouter`；`:113 build_tool_call()` 把模型的 `ResponseItem` 解析成 `ToolCall`
  - `core/src/tools/orchestrator.rs:137` `ToolOrchestrator::run()` —— 执行 + 沙箱升级重试 + 审批
  - `core/src/tools/parallel.rs` —— 并行工具调用
  - **`core/src/tools/handlers/`** ← 每个工具一个文件，`xxx.rs` = handler，`xxx_spec.rs` = 给模型的 schema
    - `shell.rs` / `shell/`（exec 命令）、`unified_exec.rs`（持久 shell 会话，配 `core/src/unified_exec/`）
    - `apply_patch.rs` + `apply_patch.lark`（patch 语法的 lark 文法！配 crate `codex-rs/apply-patch/`）
    - `plan.rs`（TODO/plan 工具）、`view_image.rs`、`current_time.rs`、`sleep.rs`
    - `mcp.rs` / `mcp_resource.rs`（MCP 工具桥接）、`dynamic.rs`、`tool_search.rs`
    - `request_permissions.rs`、`request_user_input.rs`、`request_plugin_install.rs`
    - `new_context_window.rs`、`get_context_remaining.rs` ← **模型可以自己管理上下文**
    - `multi_agents.rs` / `multi_agents_v2/` / `agent_jobs/` ← **子 agent 编排（spawn/wait/close/send_input）**
  - `core/src/tools/runtimes/` —— shell / apply_patch / unified_exec 的实际运行时
  - `core/src/tools/code_mode/` —— "code mode"（模型写代码调用工具而非 JSON function call），配 crate `code-mode`, `code-mode-host`, `v8-poc`
  - 内置 web_search：`core/src/tools/hosted_spec.rs`（服务端托管工具）

---

## 4. 沙箱 / 权限 ★

**策略类型定义**：`codex-rs/protocol/src/protocol.rs:1001` `enum SandboxPolicy`，`:914` `enum AskForApproval`。

**沙箱实现 crate `codex-rs/sandboxing/src/`**：
- `manager.rs:273` `SandboxManager`（`:280 select_initial()`, `:303 should_sandbox()`, `:321 transform()` —— 把命令包裹进沙箱），`:35 enum SandboxType`
- `seatbelt.rs:623` `create_seatbelt_command_args()` + **`seatbelt_base_policy.sbpl` / `seatbelt_network_policy.sbpl` / `restricted_read_only_platform_defaults.sbpl`**（macOS SBPL 策略文件，值得逐行读）
- `landlock.rs` （Linux Landlock + seccomp）
- `bwrap.rs`（bubblewrap）
- `windows.rs`（→ crate `windows-sandbox-rs`）
- `policy_transforms.rs`, `denial.rs`

**Linux 沙箱子进程**：`codex-rs/linux-sandbox/src/`（`main.rs`, `landlock.rs`, `bwrap.rs`, `linux_run_main.rs`）—— 通过 arg0 变身执行。

**命令级策略（允许/需审批/禁止）**：`codex-rs/execpolicy/src/`（`policy.rs`, `rule.rs`, `decision.rs`, `parser.rs`, `amend.rs`）+ 文档 `docs/execpolicy.md`。core 侧接线在 `core/src/exec_policy.rs`。

**core 里的权限/审批流**：
- `core/src/tools/sandboxing.rs` — `:157 enum ExecApprovalRequirement`, `:199 default_exec_approval_requirement()`, `:238 enum SandboxOverride`, `:42 ApprovalStore`（记住 "always allow"）
- `core/src/tools/approvals.rs:29` `enum ApprovalAction`, `:180 resolve_tool_apporval()`（注意原文拼写就是 `apporval`）
- `core/src/tools/network_approval.rs` — 网络访问审批（配 `network-proxy` crate、`core/src/network_policy_decision.rs`）
- `core/src/safety.rs:32` `assess_patch_safety()`
- `core/src/spawn.rs:20-25` — `CODEX_SANDBOX` / `CODEX_SANDBOX_NETWORK_DISABLED` 环境变量（沙箱内进程可自检）
- `core/src/guardian/` — **Guardian：用一个 LLM 来审批高危操作**，策略提示词在 `core/src/guardian/policy.md` 与 `policy_template.md`
- 权限配置：`core/src/config/permissions.rs`, `permission_profile_catalog.rs`, `resolved_permission_profile.rs`
- 用户文档：`docs/sandbox.md`

**新架构注意**：`codex-rs/exec-server/`（+ `exec-server-protocol`）把命令执行/文件系统抽象成一个独立 server（`fs_sandbox.rs`, `environment.rs`），这是较新的重构方向，和老的直接 spawn 路径并存。

---

## 5. 上下文管理 / 压缩 ★

- **历史容器**：`codex-rs/core/src/context_manager/history.rs` — `ContextManager`（`:121 record_items()`, `:141 for_prompt()`, `:162 estimate_token_count()`, `:187 remove_first_item()`, `:200 replace()`, `:256 drop_last_n_user_turns()`, `:463 truncate_function_output_payload()` —— 工具输出截断）。`normalize.rs` 做规范化，`updates.rs` 做增量更新。
- **压缩（compaction）**：
  - `core/src/compact.rs:123` `run_compact_task()`（手动 `/compact`）、`:91 run_inline_auto_compact_task()`（自动）、`:70 build_compaction_initial_context()`
  - `core/src/tasks/compact.rs` — 作为一种 SessionTask
  - `core/src/session/turn.rs:799 run_pre_sampling_compact()`、`:955 run_auto_compact()`、`:860 maybe_run_previous_model_inline_compact()` —— **触发点在 turn 循环里**
  - 服务端压缩：`core/src/compact_remote.rs`, `compact_remote_v2.rs`, `compact_remote_request.rs`, `compact_model_fallback.rs`, `compact_token_budget.rs`
  - 压缩提示词：`codex-rs/prompts/templates/compact/prompt.md` + `summary_prefix.md`（由 `prompts/src/compact.rs` include）
- **token 预算 / 上下文窗口**：`core/src/session/context_window.rs`, `core/src/session/token_budget.rs`, `core/src/state/auto_compact_window.rs`, `core/src/rollout_budget.rs`
- **注入到上下文的各种"上下文块"**：`codex-rs/core/src/context/`（一个文件 = 一种注入内容）：`environment_context.rs`, `user_instructions.rs`(AGENTS.md), `permissions_instructions.rs`, `available_skills_instructions.rs`, `plugin_instructions.rs`, `current_time_reminder.rs`, `world_state/`, `token_budget_context.rs` …… **想知道"模型到底看到了什么"，把这个目录扫一遍。**
- 模型可主动操作上下文的工具：`core/src/tools/handlers/new_context_window.rs`, `get_context_remaining.rs`

---

## 6. 提示词（system prompt）★

**⚠️ 最大的坑**：`codex-rs/core/*.md`（`gpt_5_codex_prompt.md`, `gpt-5.2-codex_prompt.md`, `gpt_5_1_prompt.md`, `gpt_5_2_prompt.md`, `prompt_with_apply_patch_instructions.md`）看起来像 system prompt，但 **grep 全仓没有任何 Rust 代码 include 它们**（只有 `core/src/session/tests.rs:1246` 引用了其中一个做测试）。它们基本是**遗留文件**。

**真正生效的 system prompt**：
- **`codex-rs/models-manager/prompt.md`** ← 主 system prompt（"You are a coding agent running in the Codex CLI…"），由 `models-manager/src/model_info.rs:17` `pub const BASE_INSTRUCTIONS: &str = include_str!("../prompt.md");` 载入。
- **`codex-rs/models-manager/models.json`** ← 模型清单（`models-manager/src/lib.rs:15` include），每个模型带 `context_window` / `tool_mode` / `apply_patch_tool_type` / 可覆盖的 `base_instructions`。**服务端可下发覆盖**（`models-manager/src/manager.rs`, `cache.rs`）。
- 用户/配置可覆盖：`core/src/config/mod.rs:682` `base_instructions`（`experimental_instructions_file` 等，见 `:3607`）。
- 传给模型：`core/src/client_common.rs:18` `struct Prompt { base_instructions: BaseInstructions, … }`。

**其他提示词模板 crate `codex-rs/prompts/templates/`**（由 `prompts/src/*.rs` 用 `include_str!` 载入）：
- `compact/prompt.md`, `compact/summary_prefix.md` — 压缩
- `permissions/approval_policy/{never,on_request,unless_trusted,on_request_rule_request_permission}.md`
- `permissions/sandbox_mode/{read_only,workspace_write,danger_full_access}.md` ← **沙箱模式解释给模型听**
- `review/rubric.md`, `review/exit_*.xml` — code review 模式
- `apply_patch_tool_instructions.md`
- `goals/*.md`, `realtime/*.md`

其他散落提示词：`core/src/guardian/policy.md`（审批 LLM）、`core/templates/collab/experimental_prompt.md`、`tui/prompt_for_init_command.md`（`/init`）、`models-manager/src/collaboration_mode_presets.rs`（plan/default 模式的 developer instructions）。

**AGENTS.md 加载**：`core/src/agents_md.rs` + `agents_md_manager.rs`，注入见 `core/src/context/user_instructions.rs`，文档 `docs/agents_md.md`。

---

## 7. 会话持久化

- **★ rollout（JSONL 会话文件）**：`codex-rs/rollout/src/`
  - `recorder.rs:84` `RolloutRecorder`（`:756 new()`, `:884 record_canonical_items()`, `:902 persist()`, `:940 load_rollout_items()`, `:671 find_latest_thread_path()`）
  - 落盘位置：`~/.codex/sessions/rollout-<ts>-<uuid>.jsonl`（见 `recorder.rs:80` 注释）；`lib.rs:23-24` 定义 `SESSIONS_SUBDIR = "sessions"` / `ARCHIVED_SESSIONS_SUBDIR`
  - `policy.rs:8` `is_persisted_rollout_item()` / `:38 should_persist_response_item()` ← **决定哪些东西写盘**
  - `compression.rs`（gzip 老会话）、`session_index.rs`、`search.rs`、`list.rs`、`reverse_jsonl_scanner.rs`（从尾部倒读）
  - **`state_db.rs`** — SQLite 索引/状态库（新路径，和 JSONL 并存）
- core 侧接线：`core/src/rollout.rs`, `core/src/session/rollout_reconstruction.rs`（resume 时把 JSONL 重建成 history）, `core/src/state_db_bridge.rs`, `core/src/thread_rollout_truncation.rs`
- **`codex-rs/state/`** — SQLite 持久层（`migrations.rs`, `log_db.rs`, `runtime/threads.rs`, `paths.rs`）
- **`codex-rs/thread-store/`** — thread 抽象（`store.rs`, `local/`, `in_memory.rs`, `live_thread.rs`）
- `codex-rs/message-history/` — shell 式历史（TUI 输入历史）
- `codex-rs/memories/` (read/write) + `ext/memories` — 跨会话记忆
- CLI 面：`codex resume / fork / archive / unarchive / delete`（`cli/src/main.rs:181-193`）
- CODEX_HOME 解析：`codex-rs/codex-home/`

---

## 8. 其他关键位置速查

| 主题 | 位置 |
|---|---|
| 配置加载 | `core/src/config/mod.rs`（4359 行！）、`core/src/config/schema.rs`、文档 `docs/config.md` / `codex-rs/config.md` |
| Session 状态 | `core/src/session/session.rs:66` 起（`SessionConfiguration`），`core/src/session/mod.rs`（`Session` 巨型结构） |
| TurnContext | `core/src/session/turn_context.rs` ← 一个 turn 的全部配置快照（cwd/sandbox/model/tools） |
| 事件协议 | `codex-rs/protocol/src/protocol.rs`（`Op`, `EventMsg`, `SandboxPolicy`, `AskForApproval`） |
| MCP 客户端 | `core/src/mcp.rs`, `core/src/session/mcp_runtime.rs`, crate `rmcp-client`, `codex-mcp` |
| Hooks | `codex-rs/hooks/`（`engine/`, `events/`, `registry.rs`），core 侧 `core/src/hook_runtime.rs` |
| Skills | `codex-rs/skills/`, `core-skills/`, `core/src/skills.rs`，文档 `docs/skills.md` |
| Plugins | `codex-rs/plugin/`, `core-plugins/`, `core/src/plugins/` |
| 子 agent | `core/src/agent/`（`registry.rs`, `control.rs`, `role.rs`, `agent_names.txt`）+ `core/src/tools/handlers/multi_agents*` |
| apply_patch | crate `codex-rs/apply-patch/` + `core/src/apply_patch.rs` |
| 认证 | `codex-rs/login/`（ChatGPT OAuth + API key）, `chatgpt/` |
| 遥测 | `codex-rs/otel/`, `analytics/`, `core/src/otel_init.rs` |
| Diff 追踪 | `core/src/turn_diff_tracker.rs` |

---

## 9. 给后续 agent 的提示（坑 & 惯例）

1. **`core` crate 是本体**，`codex-rs/core/src` 下 ~200 个文件。命名惯例：`foo.rs` 旁边一定有 `foo_tests.rs`（测试和实现分文件，用 `#[path]`/`mod` 挂进去）。**统计代码量时别把 `*_tests.rs` 算进去**。
2. **别信 `codex-rs/core/*.md` 那几个 `*_prompt.md`** —— 它们是死文件。真 prompt 在 `codex-rs/models-manager/prompt.md`（见 §6）。
3. **一个能力常常横跨 3 层**：`protocol`（类型）→ `core`（逻辑）→ `tui`/`app-server`（展示）。找东西时先在 `protocol/src/protocol.rs` grep 类型名，再回 core。
4. **新旧路径并存**：`multi_agents` vs `multi_agents_v2`、`compact_remote` vs `compact_remote_v2`、直接 spawn vs `exec-server`、JSONL rollout vs `state_db` SQLite。写分析时要注明"哪条是默认路径"—— 通常由 `codex-rs/features/` 的 `Feature` 枚举 + `models.json` 里的模型字段（如 `tool_mode`, `multi_agent_version`）决定。grep `Feature::` 能看到所有开关。
5. `turn.rs`(2510 行) / `session.rs`(1284) / `client.rs`(2443) / `config/mod.rs`(4359) / `tasks/mod.rs`(924) 是五个最大的"必读"文件。
6. 有拼写错误的公共函数名：`tools/approvals.rs:180 resolve_tool_apporval`（grep 时注意）。
7. `AGENTS.md`（仓库根，22KB）写了 OpenAI 内部的开发规范，包含不少架构线索，值得当一手资料读。
8. Bazel 文件（`BUILD.bazel`, `defs.bzl`）到处都是，可以整体忽略。
9. `codex-cli/`（npm）和 `sdk/` 里没有 agent 逻辑，别浪费时间。
