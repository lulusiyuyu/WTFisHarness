# Policy & Sandbox（策略与沙箱）— Claude Code 源码深挖

> 目标仓库：`/home/lsy/project_set/playground/WTFisHarness/claudecode-src`
> 本文所有路径相对该目录。行号基于当前 checkout。

## 0. 一句话总览

权限判定是**纯 TS 的三态规则引擎**（allow/ask/deny，外加内部第四态 `passthrough`），核心在 `src/utils/permissions/permissions.ts`；沙箱是**对外部 npm 包 `@anthropic-ai/sandbox-runtime` 的薄适配层**，真身（bubblewrap + socat + seccomp BPF / macOS sandbox-exec）不在本仓库，本仓库只有 `src/utils/sandbox/sandbox-adapter.ts`（985 行）适配器 + `src/tools/BashTool/shouldUseSandbox.ts`（153 行）决策点。**权限与沙箱是两套正交机制**：权限决定"要不要问用户"，沙箱决定"命令在什么隔离环境里跑"，并通过 `autoAllowBashIfSandboxed` 把两者耦合起来（沙箱内命令可自动放行）。

---

## 1. 权限三态：类型与数据结构

三态定义在 `src/utils/permissions/PermissionRule.ts:25-27`：

```typescript
// src/utils/permissions/PermissionRule.ts:25
export const permissionBehaviorSchema = lazySchema(() =>
  z.enum(['allow', 'deny', 'ask']),
)
```

但**实际运行时有第四态 `passthrough`**（"我这个工具没意见，交给上层通用逻辑决定"）。完整决策联合类型在 `src/types/permissions.ts:241-266`：

```typescript
// src/types/permissions.ts:241
export type PermissionDecision<Input> =
  | PermissionAllowDecision<Input>   // { behavior:'allow', updatedInput?, decisionReason? ... }
  | PermissionAskDecision<Input>     // { behavior:'ask', message, suggestions?, pendingClassifierCheck? ... }
  | PermissionDenyDecision           // { behavior:'deny', message, decisionReason }

// PermissionResult = PermissionDecision | { behavior:'passthrough', message, ... }
```

- `allow`：直接执行，可携带 `updatedInput`（工具/hook 改写过的入参）。
- `ask`：弹窗问用户，携带 `message`、`suggestions`（"下次别再问"的规则建议）、可选 `pendingClassifierCheck`（异步分类器可能在用户回答前自动放行）。
- `deny`：拒绝，带 `message` 和必填 `decisionReason`。
- `passthrough`：工具的 `checkPermissions()` 默认返回值，表示"无 tool-specific 意见"，上层会在 step 3 转成 `ask`。

**决策原因** `PermissionDecisionReason`（`src/types/permissions.ts:271-324`）是一个判别联合，枚举了所有"为什么这么判"：`rule`（命中规则）/ `mode`（当前模式强制）/ `subcommandResults`（复合命令里某子命令要审批）/ `permissionPromptTool`（外部审批工具）/ `hook`（PreToolUse/PermissionRequest hook）/ `asyncAgent`（headless 无法弹窗）/ `sandboxOverride`（`excludedCommand` 或 `dangerouslyDisableSandbox`）/ `classifier`（AI 分类器）/ `workingDir`（路径越界）/ `safetyCheck`（.git/.claude 等敏感路径，带 `classifierApprovable` 布尔）/ `other`。这套 reason 是 UI 展示和分析埋点的核心。

**权限规则** `PermissionRule`（`src/types/permissions.ts:75-79`）由三元组构成：`{ source, ruleBehavior, ruleValue }`。`ruleValue = { toolName, ruleContent? }`（`:67`）。规则的字符串形式如 `Bash(git commit:*)`，`toolName='Bash'`、`ruleContent='git commit:*'`。

`文件路径:行号`：`src/utils/permissions/PermissionRule.ts:25`、`src/types/permissions.ts:44,67-79,241-324`

---

## 2. 权限模式（PermissionMode）：七种模式

模式定义在 `src/types/permissions.ts:16-38`。**对外只有 5 种**（`EXTERNAL_PERMISSION_MODES`），另有 2 种 ant-only（`auto`、`bubble`）只在 `feature('TRANSCRIPT_CLASSIFIER')` 下存在：

```typescript
// src/types/permissions.ts:16
export const EXTERNAL_PERMISSION_MODES = [
  'acceptEdits', 'bypassPermissions', 'default', 'dontAsk', 'plan',
] as const
// InternalPermissionMode = ExternalPermissionMode | 'auto' | 'bubble'  (:28)
```

各模式行为（配置见 `src/utils/permissions/PermissionMode.ts:42-91`）：

| 模式 | 行为 | 关键代码 |
|---|---|---|
| `default` | 按规则判定，无规则则 `ask` | permissions.ts step 3 |
| `plan` | 计划模式，只读；若原本是 bypass 则可 bypass | permissions.ts:1270 |
| `acceptEdits` | CWD 内文件写入自动 allow | filesystem.ts:1366 |
| `bypassPermissions` | 跳过大部分检查直接 allow（但 deny 规则、ask 规则、safetyCheck 仍生效） | permissions.ts:1268-1281 |
| `dontAsk` | 把所有 `ask` 转成 `deny`（放在最后，不可被早返回绕过） | permissions.ts:505-517 |
| `auto`（ant-only） | 用 AI 分类器代替弹窗（YOLO classifier） | permissions.ts:520-527 |
| `bubble`（ant-only） | 内部模式 | — |

`isExternalPermissionMode()`（`PermissionMode.ts:97-105`）保证外部用户永远看不到 `auto`/`bubble`。

`文件路径:行号`：`src/types/permissions.ts:16-38`、`src/utils/permissions/PermissionMode.ts:42-91,97-105`

---

## 3. 权限判定的主管线（核心）

入口是 `src/hooks/useCanUseTool.tsx:28` 的 React hook（返回 `CanUseToolFn`），签名在 `:27`：

```typescript
// src/hooks/useCanUseTool.tsx:27
export type CanUseToolFn = (tool, input, toolUseContext, assistantMessage, toolUseID, forceDecision?) => Promise<PermissionDecision>
```

它调 `hasPermissionsToUseTool`（`permissions.ts:473`），后者调 `hasPermissionsToUseToolInner`（`permissions.ts:1158`）跑规则管线，再在外层做 `dontAsk`/`auto` 变换。

### 3.1 `hasPermissionsToUseToolInner` 的顺序（`permissions.ts:1158-1319`）

这是**判定的心脏**，严格按序：

1. **1a 整工具 deny 规则**（`:1171`）：`getDenyRuleForTool` 命中 → 立刻 `deny`。deny 优先级最高。
2. **1b 整工具 ask 规则**（`:1184`）：命中 → `ask`。但有例外：若是 Bash 且沙箱开启 + `autoAllowBashIfSandboxed` + `shouldUseSandbox(input)`，则**跳过 ask 规则**，落到 Bash 自己的 checkPermissions（`:1189-1206`）。
3. **1c 工具自身 checkPermissions**（`:1210-1223`）：先 `inputSchema.parse(input)`，再 `tool.checkPermissions()`。默认返回 `passthrough`（`Tool.ts` TOOL_DEFAULTS）。
4. **1d 工具返回 deny**（`:1226`）→ 立刻返回。
5. **1e 工具需要用户交互**（`requiresUserInteraction()`）且返回 `ask`（`:1231`）→ 返回（即使 bypass 模式也要问，如 AskUserQuestion/ExitPlanMode）。
6. **1f 内容级 ask 规则**（`:1244`）：`decisionReason.type==='rule' && ruleBehavior==='ask'`（如 `Bash(npm publish:*)`）→ 返回 ask，**bypass 模式也不能绕过**。
7. **1g safetyCheck**（`:1255`）：`.git/`、`.claude/`、shell 配置等敏感路径的 ask **bypass-immune**，必须问。
8. **2a bypass 判定**（`:1268`）：`mode==='bypassPermissions'` 或（`plan` 且 `isBypassPermissionsModeAvailable`）→ allow（reason=`mode`）。
9. **2b 整工具 allow 规则**（`:1284`）→ allow。
10. **3 passthrough → ask**（`:1300`）：没有任何规则表态，默认转 `ask`。

**关键设计**：deny/ask 规则和 safetyCheck 在 bypass 判定（step 2a）**之前**，所以 `bypassPermissions` 模式并不是万能钥匙——用户显式配置的 deny、内容级 ask、以及硬编码的敏感路径保护都能穿透 bypass。

### 3.2 外层变换 `hasPermissionsToUseTool`（`permissions.ts:473-956`）

Inner 返回后：
- 若 `allow`：auto 模式下重置连续拒绝计数（`:486-500`）。
- 若 `ask` 且 `mode==='dontAsk'`：转成 `deny`（`:508-517`）。放在最后是"不可被早返回绕过"。
- 若 `ask` 且 `mode==='auto'`（或 plan+auto active）：进入 **AI 分类器路径**（见 §4）。
- 若 `ask` 且 `shouldAvoidPermissionPrompts`（headless/后台 agent，`:932`）：先跑 PermissionRequest hook，没结果就自动 `deny`（reason=`asyncAgent`，`AUTO_REJECT_MESSAGE`）。

### 3.3 bypass-immune 子集 `checkRuleBasedPermissions`（`permissions.ts:1071-1156`）

这是 inner 的一个精简副本，只跑 step 1a-1g（规则层），**不跑** auto 分类器、mode 变换、bypass、always-allow。被 `resolveHookPermissionDecision`（`toolHooks.ts:373`）调用：当 PreToolUse hook 返回 allow 时，仍要用它检查是否有 deny/ask 规则要覆盖 hook 的放行。

`文件路径:行号`：`src/hooks/useCanUseTool.tsx:27-37`、`src/utils/permissions/permissions.ts:473-956,1071-1156,1158-1319`

---

## 4. AI 权限分类器（两套，都是 ant-only）

### 4.1 Auto-mode YOLO classifier（`feature('TRANSCRIPT_CLASSIFIER')`）

当 `mode==='auto'` 且工具判定为 `ask` 时，不弹窗而是调 AI 判"该不该放行"。流程在 `permissions.ts:520-927`：

1. 非 `classifierApprovable` 的 safetyCheck 对 auto 免疫（`:532-548`）——Windows 路径绕过、跨机 bridge 消息永远要人工。
2. PowerShell 在非 `POWERSHELL_AUTO_MODE` 下强制人工（`:572-591`）。
3. **acceptEdits 快路径**（`:600-656`）：先试"如果是 acceptEdits 模式会不会 allow"，会就跳过分类器（省 API 调用）。
4. **安全工具白名单快路径**（`:660-686`）：`isAutoModeAllowlistedTool` 命中（Read/Grep/Glob/LSP/TodoWrite/Task* 等，见 `classifierDecision.ts:56-94`）就直接 allow。
5. 否则调 `classifyYoloAction`（`yoloClassifier.ts:1012`）跑分类器。模型由 `getClassifierModel()`（`yoloClassifier.ts:1334`）决定：ant env `CLAUDE_CODE_AUTO_MODE_MODEL` > GrowthBook `tengu_auto_mode_config.model` > 主 loop 模型。支持两阶段（fast→thinking）分类。
6. 分类器 `shouldBlock`：
   - `transcriptTooLong`（超上下文窗口，确定性错误）→ headless 直接 abort，交互模式回退人工（`:822-842`）。
   - `unavailable`（API 错误）→ 看 GrowthBook gate `tengu_iron_gate_closed`（默认 true，30 分钟刷新，`CLASSIFIER_FAIL_CLOSED_REFRESH_MS = 30*60*1000` @ `:107`）：true=fail closed 拒绝，false=fail open 回退人工（`:845-876`）。
   - 正常 block → `recordDenial`，然后检查拒绝上限（见 §4.3），否则 `deny`（reason=classifier）。

### 4.2 Bash prompt classifier（`feature('BASH_CLASSIFIER')`）

在 `bashToolHasPermission`（`bashPermissions.ts:1856-1971`）里，用 Haiku 并行跑 deny/ask 两个"提示词规则"分类器（`Bash(prompt: 描述)` 形式的自然语言规则）。**注意**：`src/utils/permissions/bashClassifier.ts` 在外部构建里是**纯 stub**——`isClassifierPermissionsEnabled()` 恒返回 `false`（`bashClassifier.ts:24-26`），`classifyBashCommand` 恒返回 `{matches:false}`。这是 ant-only 功能，外部用户拿不到。

### 4.3 拒绝限流（denialTracking）

防止分类器无限拒绝空转，`src/utils/permissions/denialTracking.ts:12-15`：

```typescript
// src/utils/permissions/denialTracking.ts:12
export const DENIAL_LIMITS = {
  maxConsecutive: 3,
  maxTotal: 20,
} as const
```

`shouldFallbackToPrompting`（`:40`）：连续拒绝 ≥3 或总拒绝 ≥20 时，`handleDenialLimitExceeded`（`permissions.ts:984-1058`）触发——headless 模式直接 `throw AbortError`（"too many classifier denials"），交互模式回退到弹窗让用户复核。命中 total 上限后计数清零（`:1034-1040`）。

`文件路径:行号`：`permissions.ts:520-927,984-1058`、`yoloClassifier.ts:1012,1334`、`classifierDecision.ts:56-98`、`denialTracking.ts:12-45`、`bashClassifier.ts:24-53`

---

## 5. 危险规则剥离（防分类器绕过）

进入 auto 模式时，会剥离"能绕过分类器的危险 allow 规则"。`dangerousPatterns.ts:18-42` 定义跨平台代码执行入口：

```typescript
// src/utils/permissions/dangerousPatterns.ts:18
export const CROSS_PLATFORM_CODE_EXEC = [
  'python','python3','python2','node','deno','tsx','ruby','perl','php','lua',
  'npx','bunx','npm run','yarn run','pnpm run','bun run',
  'bash','sh','ssh',
] as const
// DANGEROUS_BASH_PATTERNS 再加 zsh/fish/eval/exec/env/xargs/sudo，ant 还加 git/curl/wget/gh/kubectl/aws/gcloud... (:44-80)
```

`isDangerousBashPermission`（`permissionSetup.ts:94-147`）判断一条规则是否危险：整工具 allow（`Bash` 无 content 或 `Bash(*)`）、或 `python:*`/`python*`/`python -*` 等交互器前缀。`stripDangerousPermissionsForAutoMode`（`permissionSetup.ts:510-553`）在进 auto 时把这些规则**暂存并移除**（`strippedDangerousRules`），退出 auto 时 `restoreDangerousPermissions` 恢复。PowerShell 同理（`isDangerousPowerShellPermission` @ `:157`，含 `iex`/`invoke-expression`/`start-process` 等 cmdlet）。

`文件路径:行号`：`dangerousPatterns.ts:18-80`、`permissionSetup.ts:94-147,157-199,510-553`

---

## 6. 规则的解析、匹配与来源

### 6.1 规则字符串解析

`permissionRuleValueFromString`（`permissionRuleParser.ts:93-133`）把 `Tool(content)` 解析成 `{toolName, ruleContent}`，处理转义括号（`\(` `\)`）。`Bash()`/`Bash(*)` 视为整工具规则（`:126`）。反向序列化 `permissionRuleValueToString`（`:144`）。还有 `normalizeLegacyToolName`（`:31`）把 `Task→Agent`、`KillShell→TaskStop`、`BashOutputTool→TaskOutput` 等旧名映射到新名。

### 6.2 匹配逻辑

`toolMatchesRule`（`permissions.ts:238-269`）：整工具匹配（规则无 content）。支持 MCP 服务级规则——`mcp__server1` 匹配 `mcp__server1__tool1`，`mcp__server1__*` 通配。Bash 的内容级匹配在 `bashPermissionRule`（`bashPermissions.ts:364`）分三类：`exact`（精确）、`prefix`（`git commit:*` → 前缀）、`wildcard`（含 `*`）。

### 6.3 规则来源与优先级

`PERMISSION_RULE_SOURCES`（`permissions.ts:109-114`）= `SETTING_SOURCES` + `cliArg` + `command` + `session`。`SETTING_SOURCES`（`settings/constants.ts:7-19`）顺序为：`userSettings`（全局）→ `projectSettings`（共享）→ `localSettings`（gitignore）→ `flagSettings`（`--settings`）→ `policySettings`（企业托管）。`getAllowRules/getDenyRules/getAskRules`（`permissions.ts:122/213/223`）按此顺序 flatMap 出所有规则。**deny 跨所有来源优先于 ask 优先于 allow**（不是来源优先，而是行为优先）。

`policySettings`/`flagSettings`/`command` 是只读的，不能删规则（`permissions.ts:1334-1339`）。托管模式 `allowManagedPermissionRulesOnly`（`permissionsLoader.ts:31`）开启时，`syncPermissionRulesFromDisk`（`permissions.ts:1419-1471`）会清掉所有非 policy 来源的规则。

`文件路径:行号`：`permissionRuleParser.ts:31,93-152`、`permissions.ts:109-114,122-231,238-269,1419-1471`、`bashPermissions.ts:364`、`settings/constants.ts:7-24`

---

## 7. 配置：settings.json 的 permissions/sandbox 段

权限配置 schema `PermissionsSchema`（`settings/types.ts:42-85`）：

```typescript
// src/utils/settings/types.ts:42
permissions: {
  allow: string[]      // 允许规则，如 "Bash(git:*)"
  deny: string[]       // 拒绝规则
  ask: string[]        // 总是询问
  defaultMode: PermissionMode
  disableBypassPermissionsMode: 'disable'
  disableAutoMode: 'disable'  // 仅 TRANSCRIPT_CLASSIFIER
  additionalDirectories: string[]  // 扩展工作目录
}
```

沙箱配置 schema `SandboxSettingsSchema`（`entrypoints/sandboxTypes.ts:91-144`）：

```typescript
// src/entrypoints/sandboxTypes.ts:91
sandbox: {
  enabled: boolean
  failIfUnavailable: boolean          // 沙箱不可用则启动即失败（硬门）
  autoAllowBashIfSandboxed: boolean   // 沙箱内 bash 自动放行（默认 true！）
  allowUnsandboxedCommands: boolean   // 是否允许 dangerouslyDisableSandbox（默认 true）
  network: { allowedDomains, allowManagedDomainsOnly, allowUnixSockets,
             allowAllUnixSockets, allowLocalBinding, httpProxyPort, socksProxyPort }
  filesystem: { allowWrite, denyWrite, denyRead, allowRead, allowManagedReadPathsOnly }
  ignoreViolations, enableWeakerNestedSandbox, enableWeakerNetworkIsolation,
  excludedCommands: string[],          // 不走沙箱的命令
  ripgrep, enabledPlatforms(undocumented, passthrough)
}
```

`autoAllowBashIfSandboxed` 默认 `true`（`sandbox-adapter.ts:471`），`allowUnsandboxedCommands` 默认 `true`（`:476`），`failIfUnavailable` 默认 `false`（`:483`）。

`文件路径:行号`：`settings/types.ts:42-85,655`、`entrypoints/sandboxTypes.ts:14-144`、`sandbox-adapter.ts:459-485`

---

## 8. 沙箱技术栈：bubblewrap + socat + seccomp / sandbox-exec

### 8.1 真身在外部包，本仓库只有适配层

`package.json:30` 依赖 `"@anthropic-ai/sandbox-runtime": "*"`（本地无 node_modules，未安装）。`sandbox-adapter.ts:18-22` 导入 `SandboxManager as BaseSandboxManager`、`SandboxRuntimeConfigSchema`、`SandboxViolationStore`。所有底层动作（`wrapWithSandbox`、`initialize`、`getFsReadConfig`、`getNetworkRestrictionConfig`、`waitForNetworkInitialization`）都 forward 给 `BaseSandboxManager`（见 `ISandboxManager` 导出对象 `:927-967`）。

### 8.2 平台与依赖

- **支持平台**：macOS、Linux、WSL2（WSL1 不支持），`isSupportedPlatform`（`sandbox-adapter.ts:491`）委托 `BaseSandboxManager.isSupportedPlatform()`。
- **Linux/WSL 底座**：**bubblewrap (bwrap) + socat + seccomp BPF filter**，见 `SandboxDependenciesTab.tsx:85`——检测 `bwrap`（`apt install bubblewrap`）、`socat`（`apt install socat`）、`seccomp filter`（"required to block unix domain sockets"，装法 `npm install -g @anthropic-ai/sandbox-runtime` 或从 `vendor/seccomp/*` 拷贝并设 `sandbox.seccomp.bpfPath`/`applyPath`）。
- **macOS 底座**：`sandbox-exec`（Seatbelt），代码里体现为"Log monitor is automatically enabled for macOS"（`sandbox-adapter.ts:772`）以及 `enableWeakerNetworkIsolation` 的 `com.apple.trustd.agent`（macOS only，`sandboxTypes.ts:129`）。
- `checkDependencies`（`:451`，memoized）返回 `{errors, warnings}`，有 error 就 `isSandboxingEnabled()` 返回 false（`:537`）。

`isSandboxingEnabled`（`sandbox-adapter.ts:532-547`）= 平台支持 && 依赖齐全 && 在 `enabledPlatforms` 列表内 && `settings.sandbox.enabled`。`getSandboxUnavailableReason`（`:562-592`）在用户显式开了沙箱但跑不起来时给出人类可读原因（fix for #34044，避免"安全配置被静默忽略"）。

`文件路径:行号`：`package.json:30`、`sandbox-adapter.ts:18-22,451-547,562-592,927-967`、`SandboxDependenciesTab.tsx:85`

---

## 9. 沙箱启动过程（讲清楚）

### 9.1 触发点

两条路径分别初始化：
- **交互式 REPL**：`screens/REPL.tsx:2371` `SandboxManager.initialize(sandboxAskCallback)`（在 `isSandboxingEnabled()` 为真时，`:2370`）。失败则 `process.stderr.write` + `gracefulShutdownSync(1)`。
- **headless / print**：`cli/print.ts:620` `await SandboxManager.initialize(structuredIO.createSandboxAskCallback())`。

启动前先查 `getSandboxUnavailableReason()`：若 `isSandboxRequired()`（enabled + failIfUnavailable）则**拒绝启动、退出码 1**（`REPL.tsx:2351-2356`、`print.ts:598-604`）；否则打警告"Commands will run WITHOUT sandboxing"（`print.ts:606-609`）。

### 9.2 initialize 内部（`sandbox-adapter.ts:730-792`）

```typescript
// src/utils/sandbox/sandbox-adapter.ts:759
initializationPromise = (async () => {
  if (worktreeMainRepoPath === undefined) {
    worktreeMainRepoPath = await detectWorktreeMainRepoPath(getCwdState())
  }
  const settings = getSettings_DEPRECATED()
  const runtimeConfig = convertToSandboxRuntimeConfig(settings)
  await BaseSandboxManager.initialize(runtimeConfig, wrappedCallback)
  settingsSubscriptionCleanup = settingsChangeDetector.subscribe(() => {
    BaseSandboxManager.updateConfig(convertToSandboxRuntimeConfig(getSettings_DEPRECATED()))
  })
})()
```

步骤：(1) 同步创建 `initializationPromise`（防竞态，`:757`）；(2) 检测 git worktree 主仓路径（缓存整个 session）；(3) `convertToSandboxRuntimeConfig` 把 CC settings 转成 runtime config；(4) 调外部包 `initialize`；(5) 订阅 settings 变更，动态 `updateConfig`。出错则清空 promise 允许重试并 graceful fail（`:782-788`）。

`wrappedCallback`（`:745-755`）包一层：若 `shouldAllowManagedSandboxDomainsOnly()` 就直接拒绝所有网络请求。

### 9.3 settings → runtime config 转换（`sandbox-adapter.ts:172-381`）

`convertToSandboxRuntimeConfig` 是核心翻译器：

- **网络**：从 `WebFetch(domain:xxx)` 的 allow/deny 规则抽出 `allowedDomains`/`deniedDomains`（`:177-220`），加上 `sandbox.network.allowedDomains`。`allowManagedDomainsOnly` 时只认 policy 来源。
- **文件系统 allowWrite**（`:225`）：默认 `['.', getClaudeTempDir()]` + `--add-dir` 目录 + `Edit(...)` allow 规则的路径 + `sandbox.filesystem.allowWrite` + worktree 主仓。
- **文件系统 denyWrite**（`:226,230-280`）：**始终拒写所有 settings.json**（防沙箱逃逸，`:230-245`）+ managed drop-in 目录 + `.claude/skills`（原始+当前 cwd）+ **bare git repo 文件**（HEAD/objects/refs/hooks/config，防 git `is_git_directory()` + `core.fsmonitor` 逃逸，见 `:257-280` SECURITY 注释）+ `Edit(...)` deny 规则。
- **denyRead**：`Read(...)` deny 规则 + `sandbox.filesystem.denyRead`。
- **ripgrep**：注入自带 rg（`:350-357`）。

**CC 特有路径前缀**（`resolvePathPatternForSandbox` @ `:99-119`）：`//path`→`/path`（绝对）、`/path`→相对 settings 目录、`~/path`/`./path` 透传。

`文件路径:行号`：`sandbox-adapter.ts:99-119,172-381,730-792`、`screens/REPL.tsx:2370-2377`、`cli/print.ts:598-620`

---

## 10. 一条 bash 命令怎么进沙箱（决策 + 执行）

### 10.1 决策：`shouldUseSandbox`（`shouldUseSandbox.ts:130-153`）

```typescript
// src/tools/BashTool/shouldUseSandbox.ts:130
export function shouldUseSandbox(input): boolean {
  if (!SandboxManager.isSandboxingEnabled()) return false
  if (input.dangerouslyDisableSandbox && SandboxManager.areUnsandboxedCommandsAllowed()) return false
  if (!input.command) return false
  if (containsExcludedCommand(input.command)) return false
  return true
}
```

`containsExcludedCommand`（`:21-128`）把复合命令 split 成子命令，逐个对 `sandbox.excludedCommands` 匹配（prefix/exact/wildcard），还迭代剥离 env 前缀（`FOO=bar`）和 wrapper（`timeout 30`）到定点。**注释明确 excludedCommands 不是安全边界**（`:18-20`）——真正的安全控制是权限系统。

### 10.2 执行：`Shell.ts:259-273`

```typescript
// src/utils/Shell.ts:259
if (shouldUseSandbox) {
  commandString = await SandboxManager.wrapWithSandbox(
    commandString, sandboxBinShell, undefined, abortSignal,
  )
  await fs.mkdir(sandboxTmpDir, { mode: 0o700 })  // 沙箱临时目录，0700 权限
}
```

`wrapWithSandbox`（`sandbox-adapter.ts:704-725`）等 `initializationPromise` 完成后 forward 给外部包，返回**包裹后的命令字符串**（Linux 上就是 `bwrap ... -- <shell> -c '<cmd>'`）。然后 `spawn` 执行（`Shell.ts:316`）。命令结束后 `SandboxManager.cleanupAfterCommand()`（`Shell.ts:392`）清理——包括 `scrubBareGitRepoFiles()`（`sandbox-adapter.ts:404-414`）删除 bwrap 在 host 上留下的 0 字节 ghost dotfiles（防 bare-repo 逃逸的后半段）。

沙箱化 PowerShell 特殊处理（`Shell.ts:247-257`）：预包装成 `pwsh -NoProfile -NonInteractive -EncodedCommand <base64>`，内层 shell 用 `/bin/sh`。

`文件路径:行号`：`shouldUseSandbox.ts:18-153`、`Shell.ts:203-273,385-393`、`sandbox-adapter.ts:404-414,704-725`

---

## 11. 网络限制：域名白名单 + ask 回调

- **域名策略**从 `WebFetch(domain:xxx)` 权限规则和 `sandbox.network.allowedDomains` 抽取（§9.3）。
- **运行时未知域名 → ask**：`SandboxAskCallback` 机制。REPL 里 `sandboxAskCallback`（`REPL.tsx:2248`）弹 `SandboxPermissionRequest` UI（`SandboxPermissionRequest.tsx`，三选项：Yes / Yes-don't-ask-again / No，后者持久化到 settings）。headless 里 `createSandboxAskCallback`（`structuredIO.ts:731-753`）通过 `can_use_tool` control_request 协议问 SDK host，用 `SANDBOX_NETWORK_ACCESS_TOOL_NAME` 工具名，失败默认拒绝。
- **Unix socket**：macOS 可按路径白名单（`allowUnixSockets`），Linux 因 seccomp 无法按路径过滤只能全开/全关（`allowAllUnixSockets`），见 `sandboxTypes.ts:25-36`。
- **本地代理**：`httpProxyPort`/`socksProxyPort` + `waitForNetworkInitialization`（`execHttpHook.ts:33` 里等代理就绪）。

`文件路径:行号`：`REPL.tsx:2248-2300`、`structuredIO.ts:731-753`、`SandboxPermissionRequest.tsx:8-66`、`sandboxTypes.ts:25-39`

---

## 12. 文件系统限制：两层

**两层防护**：(1) 应用层权限（file 工具的 checkPermissions → `checkWritePermissionForTool`）；(2) OS 层沙箱（bwrap/seatbelt 的 allowWrite/denyWrite mount）。

应用层 `checkWritePermissionForTool`（`filesystem.ts:1205-1412`）顺序：
1. deny 规则（含 symlink 解析后的路径，`:1219-1237`）。
2. 内部可编辑路径（plan 文件、scratchpad）放行（`:1245`）。
3. `.claude/**` **session 级** allow 规则可绕过安全块（仅 session，防永久授权，`:1252-1300`）。
4. **safetyCheck**（`checkPathSafetyForAutoEdit` @ `:620-665`）：可疑 Windows 路径模式（NTFS 流、8.3 名、长路径前缀、尾随点空格、DOS 设备名 CON/PRN/AUX、`...`、UNC，见 `:560-599`）→ 不可分类器批准；Claude 配置文件 / 危险文件（`.bashrc`/`.gitconfig`/`.zshrc`/`.mcp.json`/`.claude.json` 等，`DANGEROUS_FILES` @ `:57-68`；`.git`/`.vscode`/`.idea`/`.claude` 目录 @ `DANGEROUS_DIRECTORIES:74-79`）→ 可分类器批准。
5. ask 规则 → 6. acceptEdits 模式 + 在工作目录内 → allow → 7. allow 规则 → 8. 默认 ask（越界则 reason=`workingDir`）。

路径大小写归一化 `normalizeCaseForComparison`（`:90-92`）恒转小写，防 `.cLauDe/Settings.locaL.json` 绕过。`pathInAllowedWorkingPath`（`:683-707`）检查路径（含 symlink 解析）是否在 `additionalWorkingDirectories` + originalCwd 内。

`文件路径:行号`：`filesystem.ts:57-79,90-92,560-665,683-707,1205-1412`

---

## 13. Shell 限制：命令注入 + AST 安全解析

Bash 权限判定 `bashToolHasPermission`（`bashPermissions.ts:1663-2200+`）是全仓最复杂的单函数：

- **step 0 AST 解析**（`:1670-1806`）：优先用 tree-sitter（`feature('TREE_SITTER_BASH')`）把命令解析成 `SimpleCommand[]` 或 `'too-complex'`。too-complex（含命令替换/展开/控制流）→ 尊重 deny 规则后 `ask`（`:1741-1769`）。simple 但 `checkSemantics` 不过（zsh builtin/eval 等）→ ask。可通过 `CLAUDE_CODE_DISABLE_COMMAND_INJECTION_CHECK` env 关闭。
- **legacy 回退**（`:1808-1827,2078-2142`）：tree-sitter 不可用时用 `bashCommandIsSafe_DEPRECATED`（`bashSecurity.ts:2257`）跑 ~23 项正则检查（`BASH_SECURITY_CHECK_IDS` @ `:77-101`：控制字符、命令替换 `$()`/backtick、进程替换 `<()`/`>()`、zsh 展开 `=cmd`、IFS 注入、`/proc/environ` 访问、brace 展开、Unicode 空白等）。zsh 危险命令集 `ZSH_DANGEROUS_COMMANDS`（`:45-74`：zmodload/emulate/sysopen/ztcp/zsocket 等模块攻击面）。
- **沙箱自动放行**（`:1829-1843`）：`checkSandboxAutoAllow`（`:1270-1359`）——沙箱开 + autoAllow 时，若无显式 deny/ask 规则（含逐子命令检查，防 `echo && rm` 绕过），直接 allow（reason=`Auto-allowed with sandbox`）。
- **子命令与操作符**：`splitCommand` 拆分，`checkCommandOperatorPermissions` 处理 `|`/`>`/`&`，逐段验证 + 重定向目标路径约束（`checkPathConstraints` @ `pathValidation.ts:1013`，含 `cd .claude && mv x settings.json` 这类 cd+重定向绕过防护）。子命令数上限 `MAX_SUBCOMMANDS_FOR_SECURITY_CHECK = 50`（`bashPermissions.ts:103`），超了直接 ask。

`文件路径:行号`：`bashPermissions.ts:103,1270-1359,1663-2200`、`bashSecurity.ts:12-101,45-74,2257`、`pathValidation.ts:1013-1038`

---

## 14. 逃逸面（Escape Surface）在哪

按"从设计上开的口子"到"实现层的攻击面"梳理：

1. **`bypassPermissions` 模式**：最大的口子，但**不是万能**——deny 规则、内容级 ask 规则、safetyCheck（.git/.claude/shell 配置）在 step 2a 之前仍生效（`permissions.ts:1226-1260`）。有远程 kill switch：`shouldDisableBypassPermissions` 查 Statsig gate `tengu_disable_bypass_permissions_mode`（`permissionSetup.ts:1265`），命中则整个 session 禁用 bypass（`bypassPermissionsKillswitch.ts:19-47`）。
2. **`dangerouslyDisableSandbox` 参数**（BashTool input，`BashTool.tsx:242`）：让命令不进沙箱。但受 `allowUnsandboxedCommands` 门控——设为 false 时该参数被**完全忽略**（`shouldUseSandbox.ts:136-141`）。走这条路会退回默认权限（仍需人工批准）。
3. **`excludedCommands`**：明确"不是安全边界"（`shouldUseSandbox.ts:18-20`）——只是便利功能，能绕过它不算 bug，因为真正的控制是会弹窗的权限系统。
4. **危险 allow 规则**：`Bash(python:*)`/`Bash(*)` 能让模型跑任意代码绕过分类器——auto 模式下被 `stripDangerousPermissionsForAutoMode` 剥离（§5），但 default 模式下用户配了就生效。
5. **命令注入 / 解析差异**：tree-sitter AST + ~23 项正则是主要防线。已知历史逃逸（代码注释里点名）：bare git repo 逃逸（`core.fsmonitor`，`sandbox-adapter.ts:257-280` + `Shell.ts` scrub）、process substitution `>(tee .git/config)`（`pathValidation.ts:1021-1038`）、pipe 段重定向绕过（`bashPermissions.ts:1984-2055`）、zsh `=cmd` 展开、shell-quote 单引号 backslash bug。
6. **settings.json 写入**：沙箱始终 denyWrite 所有 settings 文件（`sandbox-adapter.ts:230-245`），防"改配置放权自己"。
7. **符号链接 / 大小写 / Unicode**：路径检查都做 symlink 解析 + 小写归一 + NFC 归一，防绕过。
8. **headless 的 fail 策略**：分类器不可用时看 `tengu_iron_gate_closed`（默认 fail closed）；拒绝超限直接 abort agent。

`文件路径:行号`：`permissions.ts:1226-1281`、`permissionSetup.ts:1265`、`bypassPermissionsKillswitch.ts:19-47`、`shouldUseSandbox.ts:18-141`、`sandbox-adapter.ts:230-280`

---

## 15. PreToolUse / PermissionRequest Hook 与权限的交互

工具执行前，`checkPermissionsAndCallTool`（`toolExecution.ts:599`）先跑 `runPreToolUseHooks`（`:800-862`），hook 可返回 `hookPermissionResult`（allow/deny/ask/passthrough）。然后 `resolveHookPermissionDecision`（`toolHooks.ts:332-419`）裁决：
- hook allow + 工具需交互或 `requireCanUseTool` → 仍走 `canUseTool`。
- hook allow 否则 → 跑 `checkRuleBasedPermissions`（bypass-immune 子集）——**deny 规则能覆盖 hook 的放行**（`toolHooks.ts:386-391`），ask 规则要求弹窗。
- hook deny → 直接拒。
- hook ask/无决策 → 正常流程，hook 的 ask message 作为 `forceDecision` 传下去。

hook 的 `permissionDecision` 解析在 `hooks.ts:553-616`（`hookSpecificOutput.permissionDecision` = allow/deny/ask）。这意味着**用户可以用 PreToolUse hook 完全接管权限判定**，是最外层可编程的策略点。

`文件路径:行号`：`toolExecution.ts:599-995`、`toolHooks.ts:332-419`、`hooks.ts:553-616,2823-2854`

---

## 16. 这个项目"没做"或"做得轻"的地方

1. **沙箱实现完全外置**：本仓库**没有任何** seccomp/landlock/bwrap 的实际调用代码——全在 `@anthropic-ai/sandbox-runtime` npm 包里，本仓库只有配置翻译 + 生命周期编排。想读 bwrap 参数、seccomp BPF 规则、seatbelt profile 得去那个包。
2. **无容器/VM 隔离**：不用 Docker/gVisor/Firecracker，走的是**同机进程级隔离**（bwrap namespace + seccomp / macOS sandbox-exec）。
3. **Bash prompt classifier 在外部构建里是空 stub**（`bashClassifier.ts` 恒 false），`TRANSCRIPT_CLASSIFIER`/auto 模式也是 ant-only——外部用户拿到的是"规则 + 弹窗"两层，没有 AI 分类器那层。
4. **Windows 无原生沙箱**：`isSupportedPlatform` 只认 macOS/Linux/WSL2，Windows 上沙箱直接不可用。
5. **excludedCommands 明确非安全边界**：设计上就是"便利 > 安全"，作者在注释里主动声明。
6. **默认不开沙箱**：`sandbox.enabled` 默认 false，且 `autoAllowBashIfSandboxed` 默认 true——意味着一旦开沙箱，bash 命令默认不再弹窗（安全模型从"问用户"切到"信任沙箱隔离"）。
