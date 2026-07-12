# 08 · Orchestration（编排与子 Agent）— Claude Code 源码分析

> 专题：有没有子 agent / Task 工具 / handoff？上下文如何隔离？结果如何回传？并行如何调度？plan/todo 宏观编排？多 agent 通信？
> 所有结论均指向 `claudecode-src/` 下的真实源码 `文件:行号`。

## 0. 一句话结论

Claude Code 有一套**极其成熟且分层**的编排系统：核心是 `AgentTool`（对外叫 "Task" 工具）+ `runAgent`（子循环），子 agent **复用主循环 `query()`**，通过 `createSubagentContext` 做**默认全隔离**的上下文；并行调度分两层——**同一条 assistant 消息里多个工具调用的 concurrency 分批**（cap=10）与**后台异步 agent**；宏观编排靠 `TodoWriteTool`（会话清单）+ Plan Mode；多 agent 通信靠 `SendMessageTool` + inbox 队列，之上还有 Coordinator 模式、Team/Swarm、Fork Subagent 三套更高阶玩法（大多被 `feature()` 门控）。

---

## 1. 子 Agent / Task 工具：AgentTool

**主体：`src/tools/AgentTool/AgentTool.tsx`（233KB，单文件）**。工具名 `AGENT_TOOL_NAME`，带别名 `LEGACY_AGENT_TOOL_NAME`（就是历史上的 "Task"，见 `aliases: [LEGACY_AGENT_TOOL_NAME]` @ `AgentTool.tsx:228`）。

工具描述（@ `AgentTool.tsx:230-232`）就一句 "Launch a new agent"，真正的长 prompt 在 `prompt.ts::getPrompt()`。

### 1.1 输入 schema（`AgentTool.tsx:82-138`）
基础字段：
```ts
// src/tools/AgentTool/AgentTool.tsx:82
const baseInputSchema = lazySchema(() => z.object({
  description: z.string().describe('A short (3-5 word) description of the task'),
  prompt: z.string().describe('The task for the agent to perform'),
  subagent_type: z.string().optional().describe('The type of specialized agent to use for this task'),
  model: z.enum(['sonnet', 'opus', 'haiku']).optional()...,
  run_in_background: z.boolean().optional()...
}));
```
多 agent 扩展字段（`AgentTool.tsx:93-101`）：`name`（让 agent 可被 `SendMessage({to:name})` 寻址）、`team_name`、`mode`（权限模式）、`isolation`（`'worktree'` / ant 才有 `'remote'`）、`cwd`。这些字段按 `feature()` / `USER_TYPE` 门控用 `.omit()` 从 schema 里裁掉，模型就看不到（`AgentTool.tsx:110-125`）。

### 1.2 内置 agent（`builtInAgents.ts:22`）
`getBuiltInAgents()` 返回：
- `GENERAL_PURPOSE_AGENT`（`tools:['*']`，`generalPurposeAgent.ts:25`）
- `STATUSLINE_SETUP_AGENT`
- `EXPLORE_AGENT` / `PLAN_AGENT`（受 `feature('BUILTIN_EXPLORE_PLAN_AGENTS')` + `tengu_amber_stoat` 门控，`builtInAgents.ts:50`）
- `CLAUDE_CODE_GUIDE_AGENT`（非 SDK 入口才加）
- `VERIFICATION_AGENT`（`feature('VERIFICATION_AGENT')` + `tengu_hive_evidence`）

Explore 是**只读搜索专家**：`disallowedTools` 屏蔽了 Agent/ExitPlanMode/FileEdit/FileWrite/NotebookEdit（`exploreAgent.ts:67-73`），外部用户强制 `model:'haiku'` 提速、`omitClaudeMd:true`（`exploreAgent.ts:78-81`）。

### 1.3 自定义 / 插件 agent
`loadAgentsDir.ts` 从 `.claude/agents/*.md` 的 YAML frontmatter 解析。`AgentDefinition` 是 union（`loadAgentsDir.ts:162`）：`BuiltInAgentDefinition | CustomAgentDefinition | PluginAgentDefinition`。`BaseAgentDefinition`（`loadAgentsDir.ts:106-133`）字段包含 `tools`/`disallowedTools`/`skills`/`mcpServers`/`hooks`/`model`/`effort`/`permissionMode`/`maxTurns`/`background`/`criticalSystemReminder_EXPERIMENTAL`/`initialPrompt`/`memory`/`isolation`/`omitClaudeMd` 等——一个 agent 几乎能自定义子会话的所有维度。

### 1.4 Handoff（交接回主 agent 的安全审查）
`feature('TRANSCRIPT_CLASSIFIER')` 开启时，子 agent 结束 → `classifyHandoffIfNeeded()`（`agentToolUtils.ts:389`）跑一个安全分类器审查子 agent 的产出，若判危险则在结果前面插入 `SECURITY WARNING`（`agentToolUtils.ts:461-477`），再回传给父 agent。这是唯一显式命名 "handoff" 的机制。

---

## 2. 子 Agent 循环：runAgent（复用主 query()）

**`src/tools/AgentTool/runAgent.ts`（873 行）—— 这是子 agent 真正在跑的地方。关键：它没有另写一套循环，而是直接调 `query()`（`runAgent.ts:748`）。**

```ts
// src/tools/AgentTool/runAgent.ts:748
for await (const message of query({
  messages: initialMessages,
  systemPrompt: agentSystemPrompt,
  userContext: resolvedUserContext,
  systemContext: resolvedSystemContext,
  canUseTool,
  toolUseContext: agentToolUseContext,
  querySource,
  maxTurns: maxTurns ?? agentDefinition.maxTurns,
})) { ... }
```

要点：
- **子 agent 的模型**由 `getAgentModel(agentDefinition.model, mainLoopModel, model, permissionMode)` 决定（`runAgent.ts:340`）。
- **thinking 默认关闭**：普通子 agent `thinkingConfig: { type: 'disabled' }`（`runAgent.ts:682-684`），控制 output token 成本；只有 fork 子 agent（`useExactTools`）继承父的 thinking 配置以保证 prompt-cache 命中。
- **`isNonInteractiveSession`**：异步 agent 强制 `true`（`runAgent.ts:668-672`）。
- **maxTurns 达上限**：`query()` 发 `max_turns_reached` attachment，`runAgent` 收到后 `break`（`runAgent.ts:773-787`）。query.ts 侧的判定在 `query.ts:1705-1711`。
- **finally 大扫除**（`runAgent.ts:816-859`）：清理 agent 专属 MCP server、session hooks、prompt-cache 追踪、readFileState、perfetto 注册、**从 `AppState.todos` 删掉该 agentId 的键**（防泄漏，注释解释 whale session 会 spawn 上百 agent）、`killShellTasksForAgent` 杀掉后台 bash（防 PPID=1 僵尸）。

---

## 3. 上下文隔离：createSubagentContext

**核心：`src/utils/forkedAgent.ts:345` `createSubagentContext(parentContext, overrides)`。默认哲学：ALL mutable state is isolated。**

隔离清单（`forkedAgent.ts:376-461`）：
- `readFileState`: **cloneFileStateCache** 从父克隆一份（`forkedAgent.ts:379`）
- `abortController`: 默认 `createChildAbortController(parent)`（父 abort 传播到子），可覆盖或共享（`forkedAgent.ts:350-354`）
- `getAppState`: 包一层强制 `shouldAvoidPermissionPrompts: true`（除非共享 abortController 的交互式 agent）（`forkedAgent.ts:358-374`）
- `setAppState`: **默认 no-op**（`() => {}`），仅 `shareSetAppState` 时才透传父的（`forkedAgent.ts:410-412`）
- `setAppStateForTasks`: **永远直通 root store**——即便 setAppState 是 no-op，后台 bash 任务的注册/kill 也必须落到根状态，否则变僵尸（`forkedAgent.ts:416-417`）
- 全新集合：`nestedMemoryAttachmentTriggers` / `loadedNestedMemoryPaths` / `dynamicSkillDirTriggers` / `discoveredSkillNames`（每子 agent 独立，`forkedAgent.ts:382-386`）
- `localDenialTracking`: 异步子 agent（setAppState 是 no-op）需要本地拒绝计数器（`forkedAgent.ts:420-422`）
- UI 回调（`addNotification`/`setToolJSX`/`setStreamMode`…）全部 `undefined`——子 agent **不能控制父 UI**（`forkedAgent.ts:438-442`）
- `agentId`: 每个子 agent 新生成 `createAgentId()`（`forkedAgent.ts:448`）
- `queryTracking`: **新链 + depth+1**（`forkedAgent.ts:452-455`）——这是唯一的层级计数，`depth: (parent.depth ?? -1) + 1`

同步 vs 异步 agent 的差异（在 `runAgent.ts:700-714` 调用处体现）：
```ts
// src/tools/AgentTool/runAgent.ts:700
const agentToolUseContext = createSubagentContext(toolUseContext, {
  options: agentOptions, agentId, agentType, messages: initialMessages,
  readFileState: agentReadFileState, abortController: agentAbortController,
  getAppState: agentGetAppState,
  shareSetAppState: !isAsync,          // 同步共享、异步隔离
  shareSetResponseLength: true,        // 都上报 response 指标
  ...
})
```
- **同步 agent**：与父共享 `setAppState`、`abortController`（跟父一起中断）
- **异步 agent**：全隔离，**新的、不与父 linked 的 AbortController**（`runAgent.ts:524-528`）——后台独立运行

**Transcript 隔离**：子 agent 写独立的 sidechain 文件 `agent-<agentId>.jsonl`（`recordSidechainTranscript` @ `runAgent.ts:735, 794`），并写 `.meta.json` 旁路元数据（`writeAgentMetadata` @ `runAgent.ts:738`）。

**上下文注入的差异化优化**：读只读 agent（Explore/Plan）会 `omitClaudeMd` 丢掉 CLAUDE.md（省 ~5-15 Gtok/周）、丢掉 40KB 的 stale gitStatus（`runAgent.ts:390-410`）。子 agent 有自己的 system prompt（`agentDefinition.getSystemPrompt` 或 `DEFAULT_AGENT_PROMPT` 兜底，`runAgent.ts:906-932`），自己的工具池（`resolveAgentTools`），自己的 MCP server（`initializeAgentMcpServers`，additive 叠加到父的，`runAgent.ts:95-218`）。

---

## 4. 结果回传

### 4.1 同步 agent：finalizeAgentTool → 最后一条 assistant 文本
父 agent 在 `AgentTool.call()` 里逐条消费子 agent yield 的 message（`AgentTool.tsx:1060-1126`），结束后调 `finalizeAgentTool`（`agentToolUtils.ts:276`）：
```ts
// src/tools/AgentTool/agentToolUtils.ts:297-317
const lastAssistantMessage = getLastAssistantMessage(agentMessages)
...
let content = lastAssistantMessage.message.content.filter(_ => _.type === 'text')
if (content.length === 0) { // 末条是纯 tool_use，回退到最近一条有文本的
  for (let i = agentMessages.length - 1; i >= 0; i--) { ... }
}
```
返回结构（`agentToolResultSchema` @ `agentToolUtils.ts:227`）：`{ agentId, agentType, content, totalToolUseCount, totalDurationMs, totalTokens, usage }`。最终 `call()` 返回 `{ data: { status:'completed', prompt, ...agentResult, ...worktreeResult } }`（`AgentTool.tsx:1253-1260`）。

**关键语义**：结果**不直接给用户看**，prompt 明确要求父 agent 转述——`prompt.ts:257`："The result returned by the agent is not visible to the user. To show the user the result, you should send a text message back to the user with a concise summary."

### 4.2 异步 agent：task-notification 队列回注主循环
后台 agent 由 `runAsyncAgentLifecycle`（`agentToolUtils.ts:508`）驱动，跑完 `finalizeAgentTool` → `completeAsyncAgent`（`agentToolUtils.ts:597-603`）。真正把结果送回父 agent 的是 `framework.ts` 的轮询 + 通知队列：
```ts
// src/utils/task/framework.ts:281 enqueueTaskNotification()
const message = `<${TASK_NOTIFICATION_TAG}>
<${TASK_ID_TAG}>${attachment.taskId}</${TASK_ID_TAG}>${toolUseIdLine}
<${TASK_TYPE_TAG}>${attachment.taskType}</${TASK_TYPE_TAG}>
<${OUTPUT_FILE_TAG}>${outputPath}</${OUTPUT_FILE_TAG}>
<${STATUS_TAG}>${attachment.status}</${STATUS_TAG}>
<${SUMMARY_TAG}>Task "${attachment.description}" ${statusText}</${SUMMARY_TAG}>
</${TASK_NOTIFICATION_TAG}>`
enqueuePendingNotification({ value: message, mode: 'task-notification' })  // framework.ts:289
```
这条 `<task-notification>` 作为 **user-role 消息**在父 agent 的下一个 tool round 被 drain 进主循环（print 模式解析见 `cli/print.ts:2015-2073`，REPL 侧 `screens/REPL.tsx:2582-2586`）。Coordinator 的 system prompt 甚至专门教模型识别这个 XML（`coordinatorMode.ts:144-164`）：结果的完整格式包含 `<result>`（agent 最终文本）和 `<usage>`。

**这是"结果回传"最精妙的一点**：异步 agent 的完成不是回调，而是**伪装成外部 user 消息**注入主对话流。prompt 反复警告模型"notification 从外部来，不是你自己写的，不要预测/编造 fork 结果"（`prompt.ts:93, 127`）。

---

## 5. 并行执行调度（两层）

### 5.1 第一层：单条 assistant 消息里的多工具 concurrency 分批
**`src/services/tools/toolOrchestration.ts` `runTools()`（@19）**。`partitionToolCalls`（@91）把一批 tool_use 按"是否 concurrency-safe"分组：连续的安全工具合成一批并发跑，非安全工具单独串行。
```ts
// src/services/tools/toolOrchestration.ts:8
function getMaxToolUseConcurrency(): number {
  return parseInt(process.env.CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY || '', 10) || 10
}
```
并发批走 `runToolsConcurrently`（@152），底层用 `all()` 生成器合并器（`src/utils/generators.ts:32`）——用 `Promise.race` over 一个 promise Set，达到 cap（默认 **10**）就不再启新的，有 generator 结束就从 waiting 队列补一个：
```ts
// src/utils/generators.ts:51
while (promises.size < concurrencyCap && waiting.length > 0) {
  const gen = waiting.shift()!; promises.add(next(gen))
}
while (promises.size > 0) {
  const { done, value, generator, promise } = await Promise.race(promises)
  ...
}
```
**AgentTool 本身 `isConcurrencySafe() { return true }`（`AgentTool.tsx:1273`）**——所以模型在一条消息里发多个 Agent 调用，会被并发拉起（最多 10 个同时）。`TodoWriteTool`/`EnterPlanModeTool` 也是 concurrency-safe。prompt 明确引导："If the user specifies 'in parallel', you MUST send a single message with multiple Agent tool use content blocks"（`prompt.ts:271`）。

### 5.2 第二层：后台异步 agent（run_in_background）
`run_in_background=true` 或 agent 定义 `background:true`（`AgentTool.tsx:426, 548, 567`）→ agent 脱离父 turn 独立跑，父 agent 立即拿到 `{status:'async_launched', agentId, outputFile}` 继续别的活，完成时收 task-notification。
- **自动后台化**：`getAutoBackgroundMs()` 在 `CLAUDE_AUTO_BACKGROUND_TASKS` 或 `tengu_auto_background_agents` 开启时返回 `120_000`（120s），同步 agent 跑够 2 分钟自动转后台（`AgentTool.tsx:70-77`）。
- **后台提示 UI**：`PROGRESS_THRESHOLD_MS = 2000`——同步 agent 跑够 2 秒就显示"可后台化"提示（`AgentTool.tsx:63, 873`）。
- 同步执行时用 `Promise.race([nextMessage, backgroundSignal])`（`AgentTool.tsx:886`）监听用户是否要把它踢到后台。

### 5.3 没有做的：DAG / 依赖图调度
**这里是个明确的"没做"**：不存在形式化的任务依赖图/workflow 调度器来自动编排子 agent 之间的先后依赖。并行只有两种形态——"一条消息里 fan-out" + "后台独立跑"。**跨 agent 的时序编排完全靠 LLM（主 agent / coordinator）自己用自然语言决策**（先 spawn 研究 agent、等 notification、再 spawn 实现 agent）。`WorkflowTool` 目录基本是空壳（`WorkflowTool.ts` 只有 33 字节），真正逻辑在 `LocalWorkflowTask`，属于另一条更重的线。

---

## 6. Plan / Todo 宏观编排

### 6.1 TodoWriteTool（会话任务清单）
**`src/tools/TodoWriteTool/TodoWriteTool.ts`**。存在 `AppState.todos`，**按 `agentId ?? sessionId` 分键**（`TodoWriteTool.ts:67`）——所以每个子 agent 有自己独立的 todo 列表，互不干扰。
```ts
// src/tools/TodoWriteTool/TodoWriteTool.ts:66-70
const todoKey = context.agentId ?? getSessionId()
const oldTodos = appState.todos[todoKey] ?? []
const allDone = todos.every(_ => _.status === 'completed')
const newTodos = allDone ? [] : todos   // 全完成就清空
```
prompt（`TodoWriteTool/prompt.ts`）规则：≥3 步的复杂任务才用；**任何时刻恰好一个 `in_progress`**（`prompt.ts:158`）；完成立即标记不要批量；tests 失败/实现不完整时**禁止**标 completed（`prompt.ts:166-170`）。每个 todo 要 `content`（祈使）+ `activeForm`（进行时）双形态。注意：`isEnabled() { return !isTodoV2Enabled() }`（`TodoWriteTool.ts:52`）——存在 V2 版本会替换它。还有 verification nudge：主线 agent 关闭 3+ 项且没有验证步骤时，工具结果附加"去 spawn verification agent"的提醒（`TodoWriteTool.ts:76-86, 104-113`）。

### 6.2 Plan Mode（探索/设计相位）
`EnterPlanModeTool`（`EnterPlanModeTool.ts`）把权限模式切到 `'plan'`（`applyPermissionUpdate ... {type:'setMode', mode:'plan'}` @ `EnterPlanModeTool.ts:88-94`），进入**只读探索阶段**（工具结果里注入"DO NOT write or edit any files yet" @ `EnterPlanModeTool.ts:104-118`）。设计完 `ExitPlanModeV2Tool` 提交计划给用户批准。**关键约束**：`if (context.agentId) throw '...cannot be used in agent contexts'`（`EnterPlanModeTool.ts:78-79`）——**Plan Mode 只属于主 agent，子 agent 不能进**。plan 是四种权限模式之一（`default`/`plan`/`acceptEdits`/`bypassPermissions`）。

---

## 7. 多 Agent 通信

### 7.1 SendMessageTool（点对点 / 广播）
**`src/tools/SendMessageTool/SendMessageTool.ts`**。核心语义（`prompt.ts:36`）："Your plain text output is NOT visible to other agents — to communicate, you MUST call this tool." `to` 可以是 teammate 名、`"*"`（广播，线性开销）、或 `uds:`/`bridge:`（跨会话/跨机，`UDS_INBOX` 门控）。
投递逻辑（`SendMessageTool.ts:802-860`）：
- 目标 **running** → `queuePendingMessage(agentId, message, setAppStateForTasks)` 塞进该 task 的 inbox，"delivered at its next tool round"（`SendMessageTool.ts:810-820`）
- 目标 **stopped / 已从内存驱逐** → `resumeAgentBackground({agentId, prompt, ...})` 从磁盘 transcript 恢复该 agent 并在后台继续（`SendMessageTool.ts:824, 851`）——**这就是"继续一个已完成子 agent"的 handoff/续跑机制**

prompt.ts:267 也点明：`SendMessage` 用 agent 的 ID/name 作 `to` 可续跑，"The agent resumes with its full context preserved"。

### 7.2 Coordinator 模式（纯编排者）
`feature('COORDINATOR_MODE')` + env `CLAUDE_CODE_COORDINATOR_MODE`（`coordinatorMode.ts:36-41`）。开启后主 agent 变成**纯 coordinator**，system prompt（`getCoordinatorSystemPrompt` @ `coordinatorMode.ts:111`）极其详细：
- 工具只有 Agent（spawn worker）、SendMessage（续 worker）、TaskStop（停 worker）
- 四相位工作流表格：Research(workers 并行) → Synthesis(**coordinator 亲自**) → Implementation(workers) → Verification(workers)（`coordinatorMode.ts:204-209`）
- "Parallelism is your superpower. Workers are async. Launch independent workers concurrently"（`coordinatorMode.ts:213`）
- worker 结果以 `<task-notification>` user 消息回来（`coordinatorMode.ts:144-164`）
- continue vs spawn 的决策表（按上下文重叠度，`coordinatorMode.ts:284-293`）
- **反懒惰交接**："Never write 'based on your findings' ... You never hand off understanding to another worker"（`coordinatorMode.ts:259`）

worker 的 agentType 就是字符串 `'worker'`（`workerAgent.ts:1`：`export const WORKER_AGENT = 'worker'`）。

### 7.3 Team / Swarm（进程内多 agent 协作）
`src/utils/swarm/`（含 `inProcessRunner.ts` 53KB、`teamHelpers.ts` 21KB、`permissionSync.ts` 26KB）+ 工具 `TeamCreateTool`/`TeamDeleteTool`。teammate 通过 `name` 寻址（`AgentTool.tsx:94`），可在共享终端里异步跑（`preserveToolUseResults` 保留可查看 transcript，`runAgent.ts:716-719`）。`agentNameRegistry`（`SendMessageTool.ts:804`）做名字→agentId 映射。in-process teammate 有生命周期约束：**不能 spawn 后台 agent**（`AgentTool.tsx:278, 361`）。

### 7.4 Fork Subagent（继承父上下文的隐式分身）
`feature('FORK_SUBAGENT')`（`forkSubagent.ts:32`）。**省略 `subagent_type`** → 隐式 fork：子 agent 继承父的**完整对话上下文 + system prompt**。为了 prompt-cache 共享，`buildForkedMessages`（`forkSubagent.ts:107`）构造**字节级一致的 API 前缀**：保留父的完整 assistant 消息（所有 tool_use），给每个 tool_use 填**同一个占位 result** `'Fork started — processing in background'`（`forkSubagent.ts:93`），只有末尾的 per-child directive 文本不同。`FORK_AGENT` 用 `tools:['*']` + `useExactTools`（拿父的精确工具池）+ `model:'inherit'`（`forkSubagent.ts:60-71`）。防递归 fork 靠 `isInForkChild`（扫历史里的 fork 边界 tag，`forkSubagent.ts:78-89`）。与 coordinator 互斥（`forkSubagent.ts:34`）。子 fork 收到一段强硬的"你是 fork worker，不是主 agent，直接干活、别 spawn、报告 <500 词"（`buildChildMessage` @ `forkSubagent.ts:171-197`）。

---

## 8. 值得学习的设计 & 出乎意料点

1. **子 agent = 复用主循环**：没有第二套 agent runtime，`runAgent` 直接调 `query()`，靠 context 隔离区分。极大降低维护成本，也意味着子 agent 能力上限 == 主 agent。
2. **prompt-cache 是一等公民**：`CacheSafeParams`（`forkedAgent.ts:57`）、fork 占位结果字节一致、fork 继承 thinking 配置、`contentReplacementState` 默认 clone 而非 fresh（否则父 tool_use_id 会被判成 unseen 导致 cache miss，`forkedAgent.ts:388-403`）——整个 fork 子系统是为了榨取缓存命中率而设计的。
3. **异步结果伪装成 user 消息**：`<task-notification>` 不走回调而走对话流，配合 prompt 反复教育模型"这是外部来的、别编造"。这是把"异步事件"塞进"同步对话模型"的巧妙 hack。
4. **隔离的默认值是"全隔离 + 显式 opt-in 共享"**（`shareSetAppState`/`shareAbortController`/`shareSetResponseLength`），比"默认共享 + 手动隔离"安全得多。
5. **`setAppStateForTasks` 后门**：即使 setAppState 是 no-op，任务注册/kill 也要落根状态，否则后台 bash 变 PPID=1 僵尸——注释里对这个坑写得很细（`forkedAgent.ts:414-417`、`runAgent.ts:844-847`）。
6. **queryTracking.depth 有计数但没硬上限**：递归 spawn 的防护不是深度阈值，而是 `filterToolsForAgent` 给子 agent 摘掉 Agent 工具（普通子 agent 不能再 spawn），fork 则靠历史 tag 防递归。

---

## 9. 明确"没做/做得轻/还原不全"的地方

- **无 DAG / workflow 依赖调度器**：子 agent 并行只有 fan-out + 后台两态，时序依赖全靠 LLM 自然语言决策。`WorkflowTool.ts` 是 33 字节空壳。
- **还原不完整**：`coordinator/workerAgent.ts` 只有一行 `WORKER_AGENT='worker'`，但 `builtInAgents.ts:38` 却 `require` 它的 `getCoordinatorAgents`——该函数在本 checkout 里缺失（逆向还原的缺口）。
- **Team/Swarm 深水区未细挖**：`inProcessRunner.ts`（53KB）/`It2SetupPrompt.tsx`（42KB）/`permissionSync.ts`（26KB）体量巨大，本笔记只覆盖了它们与 AgentTool/SendMessage 的接口层，内部调度未展开。
- **大量高阶编排被 `feature()` 门控**：COORDINATOR_MODE、FORK_SUBAGENT、ENABLE_AGENT_SWARMS、UDS_INBOX、VERIFICATION_AGENT 等——"源码里有 ≠ 你装的 CLI 里有"。
- **`TASK_*` 工具家族**（TaskCreate/Get/List/Output/Stop/Update）+ `src/tasks/`（LocalAgentTask/LocalShellTask/LocalWorkflowTask/RemoteAgentTask 等）是**通用后台任务框架**，AgentTool 只是它的一个消费者，本笔记聚焦 agent 编排，没有铺开整个 Task 框架。

---

## 附：关键文件索引

| 关注点 | 文件:行号 |
|---|---|
| Task 工具本体 | `src/tools/AgentTool/AgentTool.tsx:196`（`AgentTool`），`call()` @239，`isConcurrencySafe` @1273 |
| 子 agent 循环 | `src/tools/AgentTool/runAgent.ts:248`（`runAgent`），调 query @748 |
| 上下文隔离 | `src/utils/forkedAgent.ts:345`（`createSubagentContext`） |
| 结果打包 | `src/tools/AgentTool/agentToolUtils.ts:276`（`finalizeAgentTool`） |
| 异步生命周期 | `src/tools/AgentTool/agentToolUtils.ts:508`（`runAsyncAgentLifecycle`） |
| 并行分批调度 | `src/services/tools/toolOrchestration.ts:19/91/152`，cap @8 |
| 并发合并器 | `src/utils/generators.ts:32`（`all`） |
| 通知回注 | `src/utils/task/framework.ts:274-290`（`enqueueTaskNotification`） |
| Todo 清单 | `src/tools/TodoWriteTool/TodoWriteTool.ts:65`，prompt.ts |
| Plan Mode | `src/tools/EnterPlanModeTool/EnterPlanModeTool.ts:77` |
| 多 agent 消息 | `src/tools/SendMessageTool/SendMessageTool.ts:741`，prompt.ts:36 |
| Coordinator | `src/coordinator/coordinatorMode.ts:111`（system prompt） |
| Fork 分身 | `src/tools/AgentTool/forkSubagent.ts:60/107/171` |
| Agent tool prompt | `src/tools/AgentTool/prompt.ts:66`（`getPrompt`） |
| Agent 定义类型 | `src/tools/AgentTool/loadAgentsDir.ts:106`（`BaseAgentDefinition`） |
