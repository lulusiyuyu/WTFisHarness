# Recon: Claude Code 源码还原仓库 — 架构地图

> 目标仓库：`/home/lsy/project_set/playground/WTFisHarness/claudecode-src`
> 性质：从 `@anthropic-ai/claude-code` npm 包的 `cli.js.map` 的 `sourcesContent` 还原的 TypeScript 源码树（非官方，仅供研究）。
> 规模：`src/` 下约 1,987 个 TS/TSX，总计约 50 万行。
> 本文件是**导航地图**，不是代码摘录。所有路径均相对 `claudecode-src/`，行号基于当前 checkout。

---

## 0. 一分钟速览

```
用户输入 → entrypoints/cli.tsx (main)
        → main.tsx (main/run: commander 解析 + 初始化)
        → screens/REPL.tsx (Ink TUI 主界面, 897KB!)   ← 或 cli/print.ts (非交互 -p 模式)
        → QueryEngine.ts (会话级封装, submitMessage)
        → query.ts::queryLoop (★ agent 主循环, while(true))
            ├─ 压缩: services/compact/* (micro → auto → reactive)
            ├─ 调 API: services/api/claude.ts::queryModel
            ├─ 执行工具: services/tools/toolOrchestration.ts::runTools
            │            → services/tools/toolExecution.ts::runToolUse
            │                → 权限: hooks/useCanUseTool.tsx + utils/permissions/permissions.ts
            │                → 沙箱: utils/sandbox/sandbox-adapter.ts
            └─ 落盘: utils/sessionStorage.ts (~/.claude/projects/<slug>/<sessionId>.jsonl)
```

**关键认知：这个仓库有两条平行的执行路径**
1. **交互式 REPL**：`screens/REPL.tsx`（React + Ink）→ `QueryEngine` → `query()`
2. **非交互 / print 模式**（`claude -p`、SDK、stream-json）：`cli/print.ts`（21 万字节，超大）→ 直接调 `query()`

两条路径**共用** `src/query.ts` 这个核心循环。深挖循环只需要看 `query.ts`；深挖 UI/IO 才需要分叉。

---

## 1. 程序入口

| 文件 | 行号 | 说明 |
|---|---|---|
| `package.json` | — | `scripts.dev` / `start` → `bun run ./src/dev-entry.ts`。engines: bun ≥1.3.5, node ≥24 |
| `src/dev-entry.ts` | 1–145 | **还原仓库专用的开发垫片**，不是原版入口。它扫描 `src/`+`vendor/` 统计"缺失的相对导入"，若为 0 才 `await import('./entrypoints/cli.tsx')`。它还在 `globalThis` 上补了 `MACRO`（原版由 bun 构建时内联）。 |
| `src/entrypoints/cli.tsx` | `main()` @ **33**，`void main()` @ **302** | **真正的 bootstrap 入口**。全部用动态 `import()` 做快路径：`--version`(37)、`--dump-system-prompt`(53)、`--claude-in-chrome-mcp`(72)、`--chrome-native-host`(79)、`--computer-use-mcp`(86)、`--daemon-worker`(100)。最后转交给 `main.tsx`。 |
| `src/main.tsx` | `main()` @ **585**，`run()` @ **890** | 4,690 行。Commander 命令行定义、配置加载、迁移、遥测、MCP 连接、决定渲染 REPL 还是走 print 模式。 |
| `src/cli/print.ts` | 全部 | 非交互路径（`-p` / `--output-format stream-json` / SDK）。**212 KB**，是整个 headless 执行的老巢。 |
| `src/entrypoints/sdk/` | — | Agent SDK 的类型/schema（`coreTypes.ts`、`controlSchemas.ts` 等） |
| `src/entrypoints/mcp.ts` | — | `claude mcp serve` 的 MCP server 入口 |
| `src/replLauncher.tsx` | 1–22 | 一层薄封装 |

**给深挖 agent 的提示**：不要从 `dev-entry.ts` 找逻辑，那是还原者加的。真正的链条是 `entrypoints/cli.tsx` → `main.tsx` → `screens/REPL.tsx` | `cli/print.ts`。

---

## 2. ★ Agent 主循环

**`src/query.ts`（1,729 行）— 这是整个 harness 的心脏。**

| 符号 | 行号 | 说明 |
|---|---|---|
| `QueryParams` | 181–199 | 循环的输入契约：`messages` / `systemPrompt` / `userContext` / `systemContext` / `canUseTool` / `toolUseContext` / `fallbackModel` / `querySource` / `maxTurns` / `taskBudget` / `deps` |
| `State` | 204–217 | 跨迭代的可变状态：`messages`、`toolUseContext`、`autoCompactTracking`、`maxOutputTokensRecoveryCount`、`hasAttemptedReactiveCompact`、`turnCount`、`transition` |
| `query()` | **219** | 对外导出的 async generator。包一层 `queryLoop`，负责 command lifecycle 通知 |
| `queryLoop()` | **241** | 私有实现。`while (true)` 在 **307** |
| 微压缩 | 412–426 | `deps.microcompact(...)`，在 autocompact **之前** |
| 调模型 | 659 | `for await (const message of deps.callModel({...}))` |
| 工具执行 | 1382 | `runTools(toolUseBlocks, assistantMessages, canUseTool, toolUseContext)` |
| Terminal 原因 | 646/977/996/1051/1175/1182/1264/1279 | 循环退出理由枚举：`blocking_limit` / `image_error` / `model_error` / `aborted_streaming` / `prompt_too_long` / `completed` / `stop_hook_prevented` |

**依赖注入**：`params.deps ?? productionDeps()`，见 `src/query/deps.ts`。测试用它替换 `callModel` / `microcompact`。这是理解循环可测性的关键。

**周边**：
- `src/query/config.ts` — `buildQueryConfig()`，在循环入口快照一次不可变的 env/statsig/session 状态
- `src/query/stopHooks.ts`（17 KB）— Stop / SubagentStop hook 的阻断逻辑（`stopHookActive`）
- `src/query/tokenBudget.ts` — `feature('TOKEN_BUDGET')` 的 +500k 自动续跑
- `src/query/transitions.ts` — Continue 类型定义（很小）

**上一层封装：`src/QueryEngine.ts`（1,295 行）**
- `class QueryEngine` @ **184**，`async *submitMessage(...)` @ **209** — 会话级状态机：持有 `mutableMessages`、`abortController`、`permissionDenials`、`totalUsage`、`readFileState`、`discoveredSkillNames`
- `wrappedCanUseTool` @ **244** — 权限回调在这里被包一层（记录 denial）
- `export async function* ask(...)` @ **1186** — 一次性问答的便捷封装（子代理 / 侧查询常用）

---

## 3. 工具（Tools）

### 3.1 接口定义
**`src/Tool.ts`（792 行）** — 工具的类型契约：
- `ToolUseContext` @ **158**（工具能看到的一切：权限上下文、abort signal、消息、options）
- `Tool<...>` @ **362**，成员：`call()` @379、`description()` @386、`inputSchema` @394（zod）、`isEnabled()` @403、`isReadOnly()` @404、`checkPermissions()` @500、`prompt()` @518
- `ToolDef` @ **721** + 默认值 @ **758**（`isEnabled: true`、`isReadOnly: false`、`checkPermissions: allow`）— 大多数工具用 `ToolDef` 声明，只覆盖需要的字段
- `ToolPermissionContext` @ **123**

### 3.2 注册表
**`src/tools.ts`（389 行）** — 全部工具的汇总与门控。
注意开头的 biome 注释：**import 顺序不能重排**（ANT-ONLY 标记）。
工具通过三种方式被裁剪：
- `process.env.USER_TYPE === 'ant' ? require(...) : null`（REPLTool、SuggestBackgroundPRTool）
- `feature('XXX') ? require(...) : null`（SleepTool/PROACTIVE、MonitorTool/MONITOR_TOOL、Cron*/AGENT_TRIGGERS、SendUserFileTool/KAIROS…）
- 懒 require 打破循环依赖（TeamCreateTool / TeamDeleteTool / SendMessageTool）

### 3.3 工具实现
**`src/tools/`（199 文件，50,886 行）**，每个工具一个目录，内部约定：
```
tools/XxxTool/
  XxxTool.tsx      ← 工具主体（Tool 对象）
  prompt.ts        ← 该工具的 description / prompt 文本
  UI.tsx           ← Ink 渲染（结果展示）
  utils.ts, *Permissions.ts, *Validation.ts …
```
50 个工具目录（部分被 feature 裁剪）：`AgentTool` `AskUserQuestionTool` `BashTool` `BriefTool` `ConfigTool` `DiscoverSkillsTool` `EnterPlanModeTool` `EnterWorktreeTool` `ExitPlanModeTool` `ExitWorktreeTool` `FileEditTool` `FileReadTool` `FileWriteTool` `GlobTool` `GrepTool` `LSPTool` `ListMcpResourcesTool` `MCPTool` `McpAuthTool` `MonitorTool` `NotebookEditTool` `OverflowTestTool` `PowerShellTool` `REPLTool` `ReadMcpResourceTool` `RemoteTriggerTool` `ReviewArtifactTool` `ScheduleCronTool` `SendMessageTool` `SendUserFileTool` `SkillTool` `SleepTool` `SnipTool` `SyntheticOutputTool` `Task*Tool`(Create/Get/List/Output/Stop/Update) `Team*Tool` `TerminalCaptureTool` `TodoWriteTool` `ToolSearchTool` `TungstenTool` `VerifyPlanExecutionTool` `WebBrowserTool` `WebFetchTool` `WebSearchTool` `WorkflowTool`

重点子系统：
- **`tools/AgentTool/`** — 子代理（Task 工具）。`runAgent.ts`（真正跑子循环）、`resumeAgent.ts`、`forkSubagent.ts`、`builtInAgents.ts` + `built-in/`、`loadAgentsDir.ts`（用户自定义 agent）、`agentMemory.ts`
- **`tools/BashTool/`** — 最复杂的单工具。`bashPermissions.ts`、`bashSecurity.ts`、`shouldUseSandbox.ts`（153 行，沙箱决策点）、`commandSemantics.ts`、`readOnlyValidation.ts`、`sedValidation.ts`、`destructiveCommandWarning.ts`

### 3.4 工具执行编排
- **`src/services/tools/toolOrchestration.ts`** — `runTools()` @ **19**，`runToolsSerially()` @ **118**，`runToolsConcurrently()` @ **152**。并发/串行的选择逻辑在这里（依赖 `isReadOnly` / concurrency-safe）
- **`src/services/tools/toolExecution.ts`** — `runToolUse()` @ **337**，`checkPermissionsAndCallTool()` @ **599**，`validateInput` @ **683**。**权限检查 → 输入校验 → hook → call() 的完整链条在此。**

---

## 4. 沙箱 / 权限

### 4.1 权限（三层：规则 → hook → 交互式询问）
| 文件 | 说明 |
|---|---|
| `src/hooks/useCanUseTool.tsx`（203 行） | `CanUseToolFn` 类型定义 @ **27**；React hook 形式的权限入口 @ **28**。签名：`(tool, input, toolUseContext, assistantMessage, toolUseID, forceDecision?) => Promise<PermissionDecision>` |
| `src/utils/permissions/permissions.ts`（**1,486 行**，核心） | `checkRuleBasedPermissions()` @ **1071**、`hasPermissionsToUseToolInner()` @ **1158**、`getAllowRules/getDenyRules/getAskRules` @ 122/213/223、`toolMatchesRule()` @ **238**、denial 限流 @ 963/984、`syncPermissionRulesFromDisk()` @ **1419** |
| `src/utils/permissions/PermissionMode.ts`（141 行） | 四种模式：`default` / `plan`(planMode) / `acceptEdits` / `bypassPermissions` |
| `src/utils/permissions/permissionRuleParser.ts` | 规则串（如 `Bash(git commit:*)`）的解析 |
| `src/utils/permissions/bashClassifier.ts` + `yoloClassifier.ts` + `yolo-classifier-prompts/` | **LLM 辅助的命令安全分类器**（`feature('BASH_CLASSIFIER')`），值得单独深挖 |
| `src/utils/permissions/dangerousPatterns.ts` | 硬编码危险模式 |
| `src/utils/permissions/filesystem.ts` / `pathValidation.ts` | 路径级读写权限 |
| `src/utils/permissions/bypassPermissionsKillswitch.ts` | 远程 kill switch |
| `src/utils/permissions/shadowedRuleDetection.ts` | 规则遮蔽检测 |
| `src/hooks/toolPermission/handlers/` | 三种决策 handler：`interactiveHandler.ts`（弹窗）、`coordinatorHandler.ts`、`swarmWorkerHandler.ts` |
| `src/components/permissions/` | 权限 UI（PermissionRequest / PermissionDialog / SandboxPermissionRequest / PermissionRuleExplanation …） |
| `src/types/permissions.ts` | 类型 |
| `src/bridge/bridgePermissionCallbacks.ts` / `src/remote/remotePermissionBridge.ts` | 远程审批权限 |

### 4.2 沙箱
| 文件 | 说明 |
|---|---|
| `src/utils/sandbox/sandbox-adapter.ts`（**985 行**，核心） | 包装 npm 包 `@anthropic-ai/sandbox-runtime`（外部依赖，不在本仓库内）。这是唯一真正的沙箱集成点 |
| `src/tools/BashTool/shouldUseSandbox.ts`（153 行） | **决定某条 bash 命令是否走沙箱** |
| `src/entrypoints/sandboxTypes.ts` | 沙箱类型 |
| `src/utils/sandbox/sandbox-ui-utils.ts` | UI 辅助 |
| `src/components/sandbox/` | 沙箱设置面板（Config / Overrides / Dependencies / Doctor tab） |
| `src/components/SandboxViolationExpandedView.tsx` | 违规展示 |
| `src/commands/sandbox-toggle/` | `/sandbox-toggle` 命令 |

**注意**：Linux 沙箱底座是 **bubblewrap (bwrap) + socat + seccomp BPF**（见 `components/sandbox/SandboxDependenciesTab.tsx:85`），macOS 走 sandbox-exec。实际实现在 npm 包 `@anthropic-ai/sandbox-runtime` 里，**本仓库只有适配层**。深挖沙箱的 agent 要意识到这一点。

### 4.3 Hooks（用户可配置的生命周期钩子）
- **`src/utils/hooks.ts`（5,022 行！）** — 全部 hook 事件的执行。事件名：`PreToolUse`(593) / `PostToolUse`(643) / `UserPromptSubmit`(624) / `SessionStart`(627) / `SessionEnd`(772) / `Stop` / `SubagentStop` / `PreCompact`(3961) / `PostCompact`(4034) / `Notification`(3570) / `ConfigChange`(4214) / `InstructionsLoaded`(4335) / `Elicitation`(4470) / `StatusLine`(4584)
- `src/utils/hooks/` 目录 — `hooksConfigManager.ts`、`execAgentHook.ts`、`execHttpHook.ts`、`execPromptHook.ts`、`ssrfGuard.ts`、`postSamplingHooks.ts`、`AsyncHookRegistry.ts`

---

## 5. 上下文管理 / 压缩

**`src/services/compact/`（3,983 行）— 压缩策略全家桶。**

| 文件 | 行数 | 说明 |
|---|---|---|
| `autoCompact.ts` | 351 | **阈值逻辑**。`getEffectiveContextWindowSize()` @33、`getAutoCompactThreshold()` @72、`shouldAutoCompact()` @160、`autoCompactIfNeeded()` @241。常量：`AUTOCOMPACT_BUFFER_TOKENS = 13_000` @62、`WARNING_THRESHOLD_BUFFER_TOKENS = 20_000` @63、`MANUAL_COMPACT_BUFFER_TOKENS = 3_000` @65 |
| `compact.ts` | **1,705** | **主压缩实现**。`compactConversation()` @ **387**、`partialCompactConversation()` @ **772**、`buildPostCompactMessages()` @330、`stripImagesFromMessages()` @145、`truncateHeadForPTLRetry()` @243。压缩后恢复预算：`POST_COMPACT_TOKEN_BUDGET = 50_000` @123、最多恢复 5 个文件 @122、每文件 5k token @124 |
| `prompt.ts` | 374 | **压缩用的 summarization prompt**（八段式结构化摘要） |
| `microCompact.ts` | 530 | **微压缩**：只清空老的 tool_result 内容（`[Old tool result content cleared]` @36），保住 prompt cache。`microcompactMessages()` @253、`evaluateTimeBasedTrigger()` @422 |
| `apiMicrocompact.ts` | 153 | 服务端 cache-edit 版微压缩 |
| `cachedMicrocompact` / `cachedMCConfig.ts` / `timeBasedMCConfig.ts` | — | `feature('CACHED_MICROCOMPACT')` |
| `sessionMemoryCompact.ts` | 630 | 会话记忆式压缩（`tengu_sm_config`） |
| `reactiveCompact.ts` / `snipCompact.ts` / `snipProjection.ts` | 小 | `feature('REACTIVE_COMPACT')` / `feature('HISTORY_SNIP')` |
| `postCompactCleanup.ts` / `grouping.ts` / `compactWarningHook.ts` | 小 | 辅助 |

**压缩在主循环中的位置**：`query.ts:396`（snip）→ `query.ts:412-426`（microcompact）→ 之后 autocompact。三者**不互斥**。

**相关但不同的"上下文"概念（别混淆）：**
- `src/context.ts`（189 行）— **注入进 prompt 的环境上下文**：`getGitStatus()` @36、`getSystemContext()` @116、`getUserContext()` @155（都是 memoized）。`setSystemPromptInjection()` @29
- `src/context/`（9 文件）— **React Context**（UI 状态：notifications / overlay / modal / stats / voice），跟 LLM 上下文无关。**命名陷阱！**
- `src/services/contextCollapse/` — `feature('CONTEXT_COLLAPSE')`
- `src/services/tokenEstimation.ts` — token 估算
- `src/memdir/`（9 文件）— **记忆目录系统**：`memdir.ts`、`findRelevantMemories.ts`、`memoryScan.ts`、`teamMemPaths.ts`、`teamMemPrompts.ts`。主循环在 `query.ts:301` 用 `startRelevantMemoryPrefetch()` 预取
- `src/services/extractMemories/` — `feature('EXTRACT_MEMORIES')` 自动提取记忆
- `src/services/autoDream/` — KAIROS 的后台记忆整合（Orient→Gather→Consolidate→Prune）

---

## 6. 提示词（System Prompt）

| 文件 | 说明 |
|---|---|
| **`src/constants/prompts.ts`（914 行）** | **主 system prompt 组装器**。`getSystemPrompt()` @ **444** 是总入口，返回 `string[]`（分段，便于 prompt cache）。分段函数：`getSimpleIntroSection()` @175、`getSimpleSystemSection()` @186、`getSimpleDoingTasksSection()` @199、`getActionsSection()` @255、`getUsingYourToolsSection()` @269、`getAgentToolSection()` @316、`getDiscoverSkillsGuidance()` @333、`getSessionSpecificGuidanceSection()` @352、`getOutputEfficiencySection()` @403、`getSimpleToneAndStyleSection()` @430、`getHooksSection()` @127、`getSystemRemindersSection()` @131、`getOutputStyleSection()` @151、`getMcpInstructionsSection()` @160、`getBriefSection()` @843、`getProactiveSection()` @860、`getFunctionResultClearingSection()` @821、`getScratchpadInstructions()` @797。另有 `DEFAULT_AGENT_PROMPT` @ **758**（子代理默认 prompt）、`SYSTEM_PROMPT_DYNAMIC_BOUNDARY` @ **114**（缓存边界！） |
| `src/constants/prompts.ts` | env 注入：`computeEnvInfo()` @606、`computeSimpleEnvInfo()` @651、`getKnowledgeCutoff()` @713、`getShellInfoLine()` @732、`enhanceSystemPromptWithEnvDetails()` @760 |
| `src/constants/systemPromptSections.ts`（68 行） | 分段/缓存机制：`systemPromptSection()` @20、`DANGEROUS_uncachedSystemPromptSection()` @32、`resolveSystemPromptSections()` @43 |
| `src/utils/systemPrompt.ts`（123 行） | 辅助 |
| `src/utils/systemPromptType.ts` | 类型 |
| `src/tools/*/prompt.ts`（每个工具一个） | **工具 description 就是 prompt 的一部分**，各自独立文件 |
| `src/services/compact/prompt.ts` | 压缩摘要 prompt |
| `src/services/autoDream/consolidationPrompt.ts` | Dream 整合 prompt |
| `src/utils/permissions/yolo-classifier-prompts/` | 安全分类器 prompt |
| `src/outputStyles/` + `src/constants/outputStyles.ts` | 输出风格（可替换 prompt 段） |
| `src/services/api/dumpPrompts.ts` | prompt 落盘调试 |

**捷径**：`bun run dev --dump-system-prompt`（需 `feature('DUMP_SYSTEM_PROMPT')`，ant-only）可直接打出渲染后的 system prompt —— 见 `entrypoints/cli.tsx:53-71`。

---

## 7. 会话持久化

**`src/utils/sessionStorage.ts` — 核心。**
- `getProjectsDir()` @ **198** → `~/.claude/projects/`
- `getTranscriptPath()` @ **202** → `<projectDir>/<sessionId>.jsonl` — **JSONL 逐行追加**
- `getAgentTranscriptPath()` @ **247** → `agent-<agentId>.jsonl`（子代理独立 transcript）
- `writeAgentMetadata()` @283 / `readAgentMetadata()` @292（`.meta.json` 旁路文件）
- Remote agent metadata @ 305–398
- 写入：`appendEntryToFile()` / `appendEntry()`（@ 768–1097 一堆调用点）
- `MAX_TRANSCRIPT_READ_BYTES = 50MB` @229
- `isTranscriptMessage()` @139、`isChainParticipant()` @154、`isEphemeralToolProgress()` @194（决定什么进磁盘）

配套：
| 文件 | 说明 |
|---|---|
| `src/utils/sessionState.ts` | 内存中的会话状态 + 变更监听（`getSessionState()` @88） |
| `src/utils/sessionRestore.ts` | `--resume` / `--continue` 的恢复 |
| `src/utils/conversationRecovery.ts` | 崩溃恢复 |
| `src/utils/listSessionsImpl.ts` | 会话列表 |
| `src/screens/ResumeConversation.tsx`（59 KB） | resume 选择器 UI |
| `src/history.ts`（464 行） | 输入历史（≠ 会话 transcript，**命名陷阱**） |
| `src/utils/sessionStoragePortable.ts` | 可移植变体 |
| `src/utils/config.ts`（1,817 行） | `~/.claude.json` 全局配置（含 auth，有防覆写锁 @1219） |
| `src/utils/settings/settings.ts` + `settingsCache.ts` | `settings.json` 分层（user/project/local/managed） |
| `src/state/`、`src/bootstrap/state.ts`（56 KB!） | 启动期状态 |
| `src/migrations/`（11 文件） | 配置迁移 |

---

## 8. 目录结构的组织逻辑

`src/` 下 38 个目录。组织原则是**按功能域分组**，不是按层。

**核心（先看这些）**
| 目录/文件 | 规模 | 职责 |
|---|---|---|
| `query.ts` / `query/` | 1.7k + 0.6k 行 | **agent 主循环** |
| `QueryEngine.ts` | 1.3k 行 | 会话级封装 |
| `Tool.ts` / `tools.ts` / `tools/` | 51k 行 / 199 文件 | 工具契约 + 注册表 + 50 个工具 |
| `services/` | 148 文件 / 54k 行 | API、MCP、压缩、analytics、LSP、autoDream、tools 编排 |
| `services/api/claude.ts` | **3,419 行** | **模型调用层**：`queryModel()` @1017、streaming @752 / non-streaming @709、prompt cache 控制 @333-393、betas @1071、effort/taskBudget 参数 @440/479 |
| `utils/` | **574 文件 / 180k 行** | 什么都往这塞。里面有 31 个子目录（permissions/ sandbox/ memory/ git/ mcp/ shell/ skills/ swarm/ task/ telemetry/ teleport/ ultraplan/ …）**这是最大的一坨，别试图读完** |

**UI 层**
| 目录 | 规模 | 职责 |
|---|---|---|
| `screens/REPL.tsx` | **897 KB / 单文件** | 交互式主界面。⚠️ 巨型文件，用 grep 定位，不要通读 |
| `components/` | 406 文件 / 82k 行 | Ink/React 终端组件 |
| `ink/` | 100 文件 / 20k 行 | Ink 渲染器的 vendored 副本 |
| `hooks/` | 105 文件 / 19k 行 | React hooks（含 `useCanUseTool`、`toolPermission/`） |
| `vim/`、`keybindings/` | 小 | 编辑器行为 |

**命令层**
- `commands.ts`（754 行）+ `commands/`（213 文件）— 87 个斜杠命令，每个一个 kebab-case 目录（`index.ts` + `<name>.tsx`）

**特性域（大多被 `feature()` 裁剪）**
`buddy/`（宠物）、`assistant/` + `proactive/` + `services/autoDream/`（KAIROS）、`coordinator/`（多 agent 编排）、`bridge/`（33 文件，远程遥控）、`remote/`、`voice/`、`tasks/` + `Task.ts`、`skills/`、`plugins/`、`memdir/`、`upstreamproxy/`、`server/`、`ssh/`

**仓库级**
- `shims/` — 原生模块的空壳替代（让还原树能跑起来）
- `vendor/` — 原生绑定源码（audio-capture / image-processor / url-handler / modifiers-napi）
- `docs/01..07-*.md` — **还原者写的 7 篇隐藏功能分析**，质量不错，深挖 buddy/kairos/ultraplan/coordinator/bridge/feature-gates 的 agent 应该先读对应那篇
- `AGENTS.md` — 还原者的贡献指南
- `xiaohongshu/` — 无关的宣传素材，忽略

---

## 9. 给后续 9 个 agent 的关键提示（坑 & 约定）

1. **`feature('XXX')` 是编译期宏**，来自 `bun:bundle`（`import { feature } from 'bun:bundle'`）。外部构建时会 DCE 掉整块代码。约 50 个开关，全表在 `README.md`。**在源码里能看到 ≠ 你装的 CLI 里有。**
2. **`process.env.USER_TYPE === 'ant'`** 是第二层门控（200+ 处）。常见写法 `USER_TYPE === 'ant' ? require(...) : null`。
3. **GrowthBook (`tengu_*`) 是第三层**（运行时 A/B）。
4. **`utils/` 是一个 18 万行的垃圾抽屉**，但它的**子目录**是有意义的域划分。搜东西优先 `grep -r` 而不是 ls。
5. **命名陷阱**：
   - `src/context/` = React Context（UI），**不是** LLM 上下文。LLM 上下文在 `src/context.ts`（单文件）+ `services/compact/`
   - `src/history.ts` = 输入历史，**不是** 会话 transcript（那是 `utils/sessionStorage.ts`）
   - `src/hooks/` = React hooks；`src/utils/hooks.ts` = 用户配置的生命周期 hooks。**两个完全不同的东西。**
   - `src/tasks/` + `Task.ts` = 后台任务/TaskTool；`AgentTool` 才是"Task 子代理"
6. **超大文件，别通读**（用 grep + Read 的 offset/limit）：`screens/REPL.tsx`(897KB)、`cli/print.ts`(212KB)、`services/api/claude.ts`(3419行)、`utils/hooks.ts`(5022行)、`bootstrap/state.ts`(56KB)、`main.tsx`(4690行)、`utils/permissions/permissions.ts`(1486行)、`services/compact/compact.ts`(1705行)
7. **代码风格**：TS-first、ESM、`react-jsx`。很多文件**无分号 + 单引号**。有大量 `// eslint-disable-next-line custom-rules/...` —— 这些 custom-rules 名字本身泄露了内部约定（`no-top-level-side-effects`、`no-process-env-top-level`、`safe-env-boolean-check`）。
8. **`.js` 扩展名的 import 指向 `.ts` 文件**（ESM + TS 的 `allowImportingTsExtensions` 反向约定）。找文件时把 `.js` 换成 `.ts`/`.tsx`。
9. **还原不完整**：`dev-entry.ts` 会统计"缺失的相对导入"，非 0 时直接不启动。所以**不一定能真跑起来**，别浪费时间在 `bun run dev` 上，直接读码。
10. **注释质量很高**。原版工程师留了大量解释"为什么"的注释（比如 `query.ts:282-291` 解释 taskBudget 跨压缩边界的计数），这些注释是最好的文档，值得优先读。
11. **依赖注入**：`query.ts` 的 `deps` 参数（`src/query/deps.ts`）是理解可测性/mock 的钥匙。
12. **沙箱真身不在本仓库**：在 npm 包 `@anthropic-ai/sandbox-runtime` 里。本仓库只有 `utils/sandbox/sandbox-adapter.ts` 适配层 + `BashTool/shouldUseSandbox.ts` 决策点。

---

## 10. 9 个深挖方向的建议起点

| # | 主题 | 起点 |
|---|---|---|
| 1 | Agent 主循环 | `src/query.ts` → `src/query/` → `src/QueryEngine.ts` |
| 2 | 工具系统 | `src/Tool.ts` → `src/tools.ts` → `src/services/tools/toolExecution.ts` + `toolOrchestration.ts` |
| 3 | 权限模型 | `src/hooks/useCanUseTool.tsx` → `src/utils/permissions/` → `src/hooks/toolPermission/handlers/` |
| 4 | 沙箱 | `src/tools/BashTool/shouldUseSandbox.ts` → `src/utils/sandbox/sandbox-adapter.ts` |
| 5 | 上下文/压缩 | `src/services/compact/autoCompact.ts` → `compact.ts` → `microCompact.ts` + `prompt.ts` |
| 6 | System Prompt | `src/constants/prompts.ts`（`getSystemPrompt` @444）+ `systemPromptSections.ts` |
| 7 | 会话持久化 | `src/utils/sessionStorage.ts` → `sessionRestore.ts` → `config.ts` / `settings/` |
| 8 | 子代理 / 多 agent | `src/tools/AgentTool/runAgent.ts` → `src/coordinator/` → `src/utils/swarm/` |
| 9 | 模型调用 / API 层 | `src/services/api/claude.ts`（`queryModel` @1017）+ `constants/betas.ts` |
| 附 | Hooks 生命周期 | `src/utils/hooks.ts` + `src/utils/hooks/` |
| 附 | 隐藏功能/门控 | `docs/07-feature-gates.md` + `grep -rn "feature('" src/` |
