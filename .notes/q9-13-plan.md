# q9 ~ q13 专项深挖章节规划

> 原料：`docs/ClaudeCode和Codex上下文处理流程.md`（5904 行，8 轮对话）
> 本文是给写作 agent 的作业指导书。每章给出：核心回答、与已有 8 章的增量、详细大纲、md 行号映射、建议配图、交叉链接、证据边界。

---

## 零、先读这一节（写作前必看）

### 0.1 md 是"假设"，本地源码才是"事实"

md 是 ChatGPT 基于**网上的 `Rito-w/ClaudeCode`（npm source map 还原的非官方快照）**和 `openai/codex` 公开仓库做的分析。本站的标准是"所有结论指到 `文件:行号`，常量给确切值"。因此：

**写作 agent 必须把每条结论回本地源码（`claudecode-src/`、`codex-src/`）验证一遍再落笔。**

我已经抽查过，结论如下：

| md 的说法 | 本地源码验证结果 |
|---|---|
| cached microcompact 用 cache editing API、不改本地消息 | ✅ 坐实。`claudecode-src/src/services/compact/microCompact.ts:108-111`（`pinCacheEdits`）、`:300`（注释原文 `Does NOT modify local message content`）、`:210 / :371-372`（`cache_deleted_input_tokens` 基线） |
| context collapse 在公开构建里是 stub | ✅ 坐实。`contextCollapse/index.ts` 仅 51 行、`operations.ts` 7 行、`persist.ts` 1 行 |
| Codex 用 `previous_response_id` + `prompt_cache_key` | ✅ 坐实。`codex-src/codex-rs/core/src/client.rs:16 / :323-340 / :1247` |
| 压缩流水线是"toolResultBudget → snip → microcompact → collapse → autocompact" | ⚠️ **顺序对，但 md 漏了一层、函数名不准**。真实代码见 `claudecode-src/src/query.ts:365-430` |
| Claude Code 只有"三层 compact" | ❌ **过时**。本地 `services/compact/` 有 15 个文件，至少还有 `snipCompact.ts`、`apiMicrocompact.ts`、`reactiveCompact.ts`、`sessionMemoryCompact.ts`、`postCompactCleanup.ts`、`grouping.ts` —— 见 q11 |

### 0.2 `query.ts` 的真实流水线（q11 的骨架，直接抄）

`claudecode-src/src/query.ts:365-430`：

```
getMessagesAfterCompactBoundary(messages)        // :365  取最近一个 compact boundary 之后的活动上下文
  → applyToolResultBudget(...)                   // :379  单条 tool result 超预算 → 卸载/替换（来自 utils/toolResultStorage.ts）
  → snipCompactIfNeeded(...)   [feature HISTORY_SNIP]   // :400
  → deps.microcompact(...)                       // :411  pendingCacheEdits 挂在 feature('CACHED_MICROCOMPACT') 后面
  → context collapse 投影 / commit                // :428  "Runs BEFORE autocompact"
  → autocompact
```

源码里有一段**极高价值的注释**（`query.ts:368-372`），解释了为什么 budget 必须跑在 microcompact 前面：

> Enforce per-message budget on aggregate tool result size. Runs BEFORE microcompact — cached MC operates purely by tool_use_id (never inspects content), so content replacement is invisible to it and the two compose cleanly.

这句话是 q11 的题眼：**两层压缩机制能叠加，是因为一层只看 `tool_use_id`、一层只改 content，互不干涉。** 这种"为了可组合性而设计的关注点分离"是全站最值得沉淀的工程洞察之一。

### 0.3 全局证据边界清单（写作时不能当确定事实）

写作时凡涉及以下内容，必须显式标注不确定性（建议站点用统一的 `.evidence-boundary` 样式块）：

1. **非官方源码快照**：`Rito-w/ClaudeCode` 是从 npm source map 还原的，不是 Anthropic 官方仓库；常量与函数名随版本漂移（md:1145, 1553, 5093）。本地 `claudecode-src/` 同理。
2. **Anthropic 官方从未公开 Claude Code 的内部 system prompt**（md:206）。
3. **context collapse 无法逐行验证**：公开构建里 `isContextCollapseEnabled() => false`、`applyCollapsesIfNeeded()` 原样返回、`operations.ts`/`persist.ts` 是 stub。区间选择算法、摘要 prompt 原文、重叠规则、准确阈值**都无法证明**（md:4695-4710）。只能讲"调用边界 + 状态名 + 注释里透露的 90%/95% 水位"。
4. **cached microcompact 的 cache editing API 疑似内部 feature-gated 能力**：公开的 Anthropic Context Editing 文档说明常规 tool-result clearing 会让后续缓存失效。不能推断普通 Messages API 用户也能拿到这个效果（md:3593）。
5. **cached microcompact 的 `triggerThreshold` / `keepRecent` 来自 GrowthBook 远程实验**，公共仓库没有对所有用户永远有效的固定值（md:3730）。不要写"超过 10 个保留 5 个"。
6. **time-based microcompact 默认 `enabled: false`**（md:3630-3638）。讲它时要说清"这是默认关闭的实验路径"。
7. **Codex SQLite 文件名 `state_<version>.sqlite` 的版本号是实现细节**（md:2643-2649）。
8. **服务端内部 token 序列不承诺可由 JSON 字段顺序推导**（md:4458）。讲 tools 缓存位置时不能说死。
9. **"Codex 没有 X" 应写成 "当前公开源码中没有看到 X"**（md:4921 自己就是这么限定的）。

---

## 一、五章总览

| 编号 | slug | 一句话标题 | 主要覆盖 md 轮次 |
|---|---|---|---|
| q9 | `q9-multi-turn-state` | 多轮会话是怎么攒起来的？为什么每一轮都要把整段历史重发一遍？ | 轮 1、2、3、5 |
| q10 | `q10-streaming-tool-calls` | LLM 还在吐字，工具就已经跑起来了？ | 轮 4（前半）、5（工具部分） |
| q11 | `q11-context-recycling` | 上下文满了怎么办？——一套五级回收体系 | 轮 4（后半）、6、8 |
| q12 | `q12-prompt-cache-engineering` | 为了让几万个 token 不被重算，harness 到底做了多少事？ | 轮 3、7、9 |
| q13 | `q13-tool-mcp-skill` | Tool、MCP、Skill 到底有什么区别？ | 轮 4（后半）、5（尾部） |

**分类逻辑**：q9 是"空间轴"（一次请求由什么组成 + 它如何随时间增长）；q10 是"时间轴"（一次请求内部，流、工具、结果如何交错）；q11 是"当空间不够时怎么办"；q12 是"当空间够但重算太贵时怎么办"；q13 是"工具这一格里到底能塞几种东西"。q11 和 q12 是一枚硬币的两面——**压缩省的是上下文，缓存省的是算力，而压缩会破坏缓存**——这个张力是两章共同的戏剧冲突，必须互相交叉链接。

---

## 二、q9 · `q9-multi-turn-state`

### 标题
**多轮会话是怎么攒起来的？——为什么每一轮都要把整段历史重发一遍？**

导语（"你带着一个具体问题来"）：你和 agent 聊了 20 轮，它"记得"第 3 轮说过的话。那这 20 轮存在哪？第 21 次请求发出去的时候，前面 20 轮是不是又原封不动地重传了一遍？这不符合网络工程直觉——用一个 session id 加上新增内容不就行了吗？

### 核心回答
> **"记得"是个幻觉：Messages API 是无状态的，客户端每一轮都从本地重新构造一份"当前有效上下文"完整发出去。所以本地存储是增量的（JSONL 追加），网络传输是全量的（每次重发）。你想要的那个"session id + delta"方案不是没人想到——它在 Anthropic 侧被实现成了 prompt cache（省的是算力不是带宽），而在 Codex 侧真的存在（`previous_response_id`），但只在同一个用户 turn 内、且请求的其余属性完全不变时才敢用。**

### 与已有章节的增量（重要，避免和 q1 打架）
- **q1** 讲的是**字段级解剖**：某个常量叫什么、`paramsFromContext` 在第几行、CLAUDE.md 注入成第几条消息。它回答"一次请求长什么样"。
- **q9 讲的是状态机**：这份请求**如何随时间演化**。q1 是快照，q9 是录像。
- q9 独有、q1 完全没有的：**两种"轮"的区分**（用户大轮次 vs 一次请求内部的工具小轮次）、**四层存储**（Codex）、**无状态协议的工程后果**、**`previous_response_id` 增量续接**、**`getUserContext` 被 memoize 导致 CLAUDE.md 中途改了不生效**这个反直觉陷阱。
- 写作纪律：q9 里凡是要复述"system 里有什么/CLAUDE.md 在哪"，一律**一句话带过 + 链到 q1**，不重复展开。

### 详细大纲

**1. 先把"几块"这个问题问清楚（抽象层次的混乱）**
- 用户的原始困惑（md:1157-1161）："不是说有三部分吗？还是有几部分啊？"
- 三种正交的切法，同一份请求：
  - **API 协议层 = 3 个容器**：CC 是 `system[] / messages[] / tools[]`；Codex 是 `instructions: String / input: Vec<ResponseItem> / tools[]`（md:1287-1352, 2386-2441）
  - **内容语义层 = 七八类**：身份与全局规则 / 环境与 git / CLAUDE.md 与 memory / 用户消息 / assistant 消息 / tool_use 与 tool_result / 图片与 PDF / 工具 schema（md:1356-1394）
  - **缓存扁平层 = 一条前缀链**：`tools → system → messages`（md:1443-1459）→ 这一层交给 q12 讲透，此处只点破"还有第三种看法"
- 关键纠正：`tool_result` **不是第四个顶层部分**，它是 `messages[] → role=user → content block type=tool_result`（md:1463-1496）
- 一句话心智模型：`ModelContext = Policy/instructions + Available capabilities + Conversation state`（md:4129-4144）—— 三者逻辑并列，不存在"谁在最后"
- 两家的形态差异（这里要讲透，是理解后面一切的钥匙）：
  - Anthropic：**二级结构**（message → content block），工具调用必须包进 assistant/user 消息壳里
  - Responses：**事件化扁平结构**，`input[]` 里 `function_call`、`function_call_output`、`reasoning`、`compaction item` 各自就是独立的一等 `ResponseItem`（md:2445-2528）

**2. 两种"轮"（本章的核心概念）**
- 大轮次：用户 U1 → A1 → U2 → A2（md:394-430）
- 小轮次：一次用户请求内部，Read → Grep → Edit → Bash，实际调了 5 次 API（md:432-479, 785-837）
- Codex 的三层命名更清楚：`Thread > User Turn > Sampling Request`（md:2684-2746）——建议全站统一采用这套术语
- 结论：上下文增长的主力**往往不是用户多说了几句，而是一次任务内部的工具循环**

**3. 用户的 prompt 到底存在哪**
- ClaudeCode 两份状态（md:618-696）：
  - 内存：React state 的 `messages` 数组，**一条按时间排序、带 role 的消息流**（不是分开的 `userPrompts[]` + `toolResults[]`）
  - 磁盘：`~/.claude/projects/<编码路径>/<session-id>.jsonl`，增量追加，带 `uuid / parentUuid / sessionId / cwd / gitBranch`
- Codex **四层存储**（md:2532-2681，本站首次系统讲）：
  | 层 | 作用 |
  |---|---|
  | 内存 `ConversationHistory<ResponseItem>` | 下一次 sampling 需要看到的活动上下文 |
  | rollout JSONL（`~/.codex/sessions/YYYY/MM/DD/rollout-<ts>-<uuid>.jsonl`） | **完整 thread 的事件真相源** |
  | SQLite（`threads` 表，存 `rollout_path`） | 线程元数据、索引、分页、搜索 |
  | `~/.codex/history.jsonl` | 只是"终端历史命令召回"，**不是 transcript** |
- 纠正一个常见误解：**SQLite 不是消息的唯一真相源**，rollout JSONL 才是；SQLite 里存的是指向 JSONL 的 `rollout_path`（md:2605-2641）
- 本地验证提示：`codex-src/codex-rs/state/migrations/0001_threads.sql` 是 md 引用的那张表；本地还有 0002~0040 共 40 个迁移，写作时可以顺手核一下 `threads` 表当前的真实字段

**4. 那为什么不能只发 `conversation_id` + delta？**
- 用户提出的方案原文（md:841-855）
- 硬约束：Anthropic Messages API 在这一层是**无状态 API**，官方要求多轮由客户端提供历史（md:857-867）
- 工程收益（md:869-877）：请求自包含好重试 / 不依赖 sticky session / 本地可编辑可分叉可恢复 / 可切模型切后端 / 一次失败不会让远端与本地状态不一致
- 代价：**A（上传字节数）没省，B（模型重算 token）靠 prompt cache 省了**（md:881-967）
- 金句（可直接引用）："它实现的是**计算层面的增量**，而不是网络传输层面的增量。"（md:967）

**5. 但 Codex 真的做了网络增量**
- 同一个用户 turn 内，Responses WebSocket 检测"严格前缀延伸"，改发 `previous_response_id + 新增 items`（md:2836-2904）
- 触发条件极其苛刻：`responses_request_properties_match()` 要求 model / instructions / tools / tool_choice / parallel_tool_calls / reasoning / store / stream / include / service_tier / prompt_cache_key / text 全部相等（md:4308-4318, 5626-5665）
- 边界：**跨用户 turn 不复用**——新 turn 要建新的 `ModelClientSession`，因为 `x-codex-turn-state` sticky token 不能跨 turn（md:2874-2890, 5579-5592）
- 本地锚点：`codex-src/codex-rs/core/src/client.rs:16`（模块注释）、`:323-340`（属性比对）、`:1247`（`previous_response_id: Some(last_response.response_id)`）

**6. 陷阱：改了 CLAUDE.md，下一轮不一定生效**
- `getUserContext` 是 `memoize` 的，源码注释：`This context is prepended to each conversation, and cached for the duration of the conversation.`（md:1171-1206）
- 所以"我改了 CLAUDE.md 再发 U2"→ **U2 很可能仍带着 v1**
- 可靠的刷新方式：重启会话，或触发会重读根 CLAUDE.md 的流程（如 `/compact`）
- 特例：Claude 自己用 Edit 改了 CLAUDE.md → 这次 Edit 的 tool_result 在历史里，模型"知道文件变了"，但**不等于 memoize 的 `userContext.claudeMd` 被刷新了**（md:1232）
- 附带事实：CLAUDE.md 完整加载；auto memory 的 MEMORY.md 默认只加载前 200 行 / 25KB；子目录 CLAUDE.md 按需加载（md:503-508）
- 这个陷阱的缓存后果 → 链到 q12

**7. 合起来：一次请求的完整装配流水线**
- 伪代码 `onUserPrompt()`（md:1054-1116）——建议原样保留，它是全 md 最好的一段总结
- 状态机公式（md:552-582）：
  ```
  localTranscript = compactedHistory + humanMessages + assistantMessages + toolResults + attachments
  request         = currentSystemBlocks + prependedProjectContext + normalize(localTranscript)
                    + currentToolSchemas + cacheMarkers
  ```
- 发请求前的防御性修正（md:538-548）：消息正规化 / 补齐孤立 `tool_use` 的错误结果 + 移除孤立 `tool_result` / 剥离不兼容字段 / 删除超限的旧图片媒体 / MCP defer loading

**8. 收尾：CC vs Codex 全景对比表**
- 直接用 md:3409-3425 那张表（API / 顶层指令 / 历史 / 工具调用 / 工具结果 / 配对字段 / 本地会话 / 本地 SQL / 用户输入历史 / 网络调用 / 服务端续接 / Compact）
- 最终心智模型图（md:3429-3473）

### md 行号映射
| 小节 | md 行号 |
|---|---|
| 三种切法 / 几块 | 1287-1528, 2386-2528, 4106-4144 |
| 两种轮 | 394-479, 785-837, 2684-2746 |
| 存在哪 | 618-696, 2532-2681 |
| 为什么不发 delta | 841-967 |
| Codex 增量续接 | 2798-2904, 4298-4364, 5579-5665 |
| CLAUDE.md memoize 陷阱 | 483-508, 1165-1232 |
| 装配流水线 | 212-249, 538-582, 1050-1116 |
| 对比表 / 心智模型 | 3409-3473 |

### 建议配图（SVG）
1. **「三种切法」三联图**：同一份请求体，左=协议容器（3 个盒子）、中=语义分类（7 类彩色标签，用连线指回 3 个盒子）、右=缓存扁平链（一条竖直 token 流）。**这是本章的招牌图。**
2. **「两种轮」时序图**：横轴时间。上排是用户大轮次（U1/A1/U2/A2 稀疏），下排展开 U1 内部的 5 次 API 调用（密集），用虚线框圈出"一个大轮次 = 5 次请求"。
3. **「本地增量 vs 网络全量」对照图**：左边 JSONL 一行行 append（细箭头）；右边每次请求都是一整个胖矩形（粗箭头），矩形逐次变长。一眼看出不对称。
4. **Codex 四层存储图**：内存 ConversationHistory 在中心，三条支线分别指向 rollout JSONL（粗，标"真相源"）、SQLite（标"索引/元数据"，画一条 `rollout_path` 指针回 JSONL）、history.jsonl（细，标"只是命令召回"）。
5. **`previous_response_id` 增量链图**：同一 turn 内 Sampling 1→2→3 只发 delta；用户提交 U2 时链条断裂，回到全量。

### 交叉链接
- q1（字段级解剖，"想知道每个字段的确切常量看这里"）
- q12（"为什么全量重发还不算太亏"）
- q11（"历史长到装不下时怎么办"）
- q10（"小轮次内部的时序细节"）
- 组件页 05-context-state、02-agent-loop
- 前置页 f2-how-llm-is-called、f4-two-architectures

---

## 三、q10 · `q10-streaming-tool-calls`

### 标题
**LLM 还在吐字，工具就已经跑起来了？——流式 tool call 的解析、调度与回填**

导语：你以为的流程是"等 LLM 说完 → 解析 → 调工具 → 等结果 → 再问 LLM"。真实的 harness 比这激进得多：它在 SSE 流中途就能把一个工具发出去执行；也比这保守得多：它绝不会拿半截 JSON 去猜参数。

### 核心回答
> **执行的触发点不是"整条回复结束"，而是"某一个 tool_use 内容块闭合"（`content_block_stop` / `OutputItemDone`）。参数必须完整、schema 校验通过、权限允许、并发安全——四个条件齐了就立刻开跑，可以和模型继续输出重叠。但工具结果绝不可能"写回"正在进行的那条 HTTP 响应流——要让模型看见结果，只能发起下一次请求。这就是 agent loop 必须存在的物理原因。**

### 与已有章节的增量
- **q6（最小可运行 agent-loop）** 讲的是循环骨架；**q10 讲的是循环内部那一次 API 调用的微观时序**——SSE 事件级别、工具并发级别。q6 是 while 循环，q10 是 while 循环体里的一帧。
- **q5（needs_follow_up）** 讲"什么时候跳出循环"；q10 讲"一帧之内发生了什么"。
- **q7（进程管控）** 讲工具进程的超时与杀进程；q10 讲工具**什么时候被启动、能不能并发启动**——调度侧，不是执行侧。
- q10 独有：流式 JSON 累积策略（以及为什么**故意不做** partial parse）、`StreamingToolExecutor` + `isConcurrencySafe`、tool result 进 messages 的**两步走**、孤立 `tool_use` 的合成错误结果。

### 详细大纲

**1. 一个 tool call 在 SSE 里长什么样**
- 事件序列原文（md:1561-1579）：`message_start → content_block_start(type=tool_use, id, name) → content_block_delta(partial_json) × N → content_block_stop → message_delta → message_stop`
- 关键：**参数是被切成多个 `input_json_delta.partial_json` 碎片流过来的**，中途拼出来的字符串可能是非法 JSON

**2. 为什么 harness 只累积字符串、不做增量解析**
- 源码策略：`if (delta.type === 'input_json_delta') contentBlock.input += delta.partial_json`（md:1585-1589）
- **源码注释给出的理由是性能**：SDK 那种"每来一个 delta 就 partial parse 一次"的高级封装是近似 O(n²) 的开销，所以 Claude Code 自己只做字符串拼接（md:1591）
- 这是一个很好的"工程品味"案例：**便利的抽象在流式高频场景下是有代价的**
- 正确姿势：累积 → 等 `content_block_stop` → 一次性 `JSON.parse` → schema 校验 → 执行（md:1603-1609）

**3. 要等整条回复结束吗？——不要**
- 一个内容块 `content_block_stop` 就 yield 一个完整 assistant 内容块，立刻可以交给工具执行器（md:1611-1635）
- 时序图（md:1639-1656）：LLM 还在输出 tool_use#2 时，Tool#1 已经在跑了
- "马上调用工具"的**精确定义**（md:1658-1662）：
  > 一旦某个 tool-use block 的参数完整、schema 校验通过、权限允许、并且并发条件满足，就尽快开始执行。
- Codex 侧完全同构：累积 tool argument delta（可以实时显示给 UI/diff consumer），但**只有收到 `OutputItemDone(FunctionCall)` 才认为可以安全分派** → ToolRouter → 权限与 sandbox 检查 → 异步执行（md:2908-2955）

**4. 那 harness 在等待期间干什么？**
- 从用户任务看：要等。从程序并发看：不是空等（md:1664-1680）
- 可以同时做：继续消费 SSE / 执行已完整的工具 / 显示进度 / 接收后续闭合的 tool call / 并行运行安全工具 / 处理取消与权限确认
- `StreamingToolExecutor` + `isConcurrencySafe()`（md:1681-1696）：
  - 全并发安全 → 并行
  - 遇到有副作用的 → 保守串行或独占
  - **即使完成顺序不同，结果仍按调用顺序管理**，以保持消息结构稳定 ← 这点很关键，协议要求配对顺序
  - 例子：`Read(A) / Read(B) / Grep` 可并行；`Edit(A)` 保守；`Bash(rm ...)` 要权限确认并独占
- 本地锚点：`claudecode-src/src/services/tools/StreamingToolExecutor.ts`（文件确实存在，写作时读它，把 md 的描述换成真行号）

**5. tool result 是怎么进 messages 的——分两步**
- **第一步**：工具完成 → 正规化成 `{role: 'user', content: [{type: 'tool_result', tool_use_id, content}]}` → 放进**本轮的临时 `toolResults` 数组**（md:1723-1746）
- **第二步**：本轮流结束后，拼成下一轮的 active messages（md:1748-1760）：
  ```ts
  messages: [...messagesForQuery, ...assistantMessages, ...toolResults]
  ```
- **它不是"实时插进正在进行的消息流"**——这是本节的题眼（md:1781-1785）：
  > tool result 不能"写回正在进行的那一个 HTTP 响应流"。当前响应流是服务器到客户端的输出通道。要让模型看见结果，必须结束或完成当前调用后，发起另一次 Messages API 请求。
- **这就是 agent loop 为什么必须存在**——不是设计选择，是 HTTP 半双工的物理约束。写作时把这句话立成整章的中心论点。

**6. 流结束时的收尾：不能留下孤立的 tool_use**
- 流结束后调 `getRemainingResults()` 等剩余工具（md:1705-1711）
- 中断/错误时**生成合成的错误 tool_result**，避免孤立 `tool_use` —— 因为 API 协议不允许（md:1711）
- 这条和 q9 §7 的"配对修复"是同一件事的两个位置（发送前修复 vs 产生时避免）

**7. 一个回复里有多个工具调用**
- 可以在 `tool_1` 闭合时就启动它，同时继续接收 `tool_2`（md:1787-1820）
- 下一轮消息形态：一条 assistant 消息里两个 `tool_use`，一条 user 消息里两个 `tool_result`
- 不是 `模型 → Tool1 → 模型 → Tool2 → 模型`，而是 `模型 → [Tool1, Tool2, Tool3] → 并发执行 → 模型`，**显著减少 API 往返**（md:1822-1836）

**8. 两家的回填协议对比**
- CC：assistant `tool_use` block（`tool_use_id`）→ user `tool_result` block
- Codex：`FunctionCall` ResponseItem（`call_id`）→ `FunctionCallOutput` ResponseItem，**结果本身就是独立 input item，不用包进 user 消息**（md:2959-3028）
- Codex 还有更泛化的形式：`CustomToolCall/Output`、`ToolSearchCall/Output`、`LocalShellCall`（md:3030-3042）
- 共同点五连（md:3010-3019）：都要 ID 配对 / 都要等参数完整 / 都由 harness 实际执行 / 都要下一次 sampling 模型才看得见 / 都支持并行

**9. 校准后的伪代码**
- md:2306-2352 的 `while(true)` 伪代码 + md:3050-3098 的 Rust 版——两家对照着放，会非常有说服力
- 收尾金句（md:2354-2356）

### md 行号映射
| 小节 | md 行号 |
|---|---|
| SSE 事件序列 / 累积策略 | 1555-1609 |
| 不等整条回复 | 1611-1662 |
| harness 在干什么 / 并发 | 1664-1721 |
| tool result 两步走 | 1723-1785 |
| 多个工具调用 | 1787-1836 |
| Codex 流式执行 | 2908-2955 |
| 回填协议对比 | 2959-3042 |
| 伪代码 | 2304-2356, 3046-3098 |

### 建议配图（SVG）
1. **SSE 事件流 → 工具执行重叠时序图**（本章招牌图，基于 md:1639-1656 的 ASCII 图）：上方一条 LLM SSE 时间轴（text → tool_use#1 闭合 → tool_use#2 闭合 → message_stop），下方两条工具执行条带在 LLM 还没说完时就已经开始，最右边标出"下一次 API 必须等流结束 + 剩余结果"。
2. **「半截 JSON」反例图**：三个 delta 碎片拼接过程，前两步标红 ✗（非法 JSON），`content_block_stop` 后标绿 ✓（可 parse）。
3. **tool result 两步走图**：临时 `toolResults[]` 盒子 →（流结束）→ 拼进 `active messages` 盒子。中间画一道墙，标注"HTTP 响应流是单向的，结果回不去"。
4. **并发安全调度图**：`Read/Read/Grep` 三条并行条带 vs `Edit`/`Bash(rm)` 独占条带；旁注"完成顺序可乱，消息顺序必须稳"。
5. **两家协议对照图**：左 Anthropic 二级结构（message 壳里套 block），右 Responses 扁平 item 流。

### 交叉链接
- q6（最小 agent-loop：这一章是它的"一帧展开"）
- q5（循环何时结束）
- q7（工具进程的超时与杀进程）
- q9（下一轮消息是怎么拼的）
- q11（tool result 太大时，进 messages 前会先被卸载/截断）
- 组件页 02-agent-loop、03-tool-registry

---

## 四、q11 · `q11-context-recycling`

### 标题
**上下文满了怎么办？——从"卸载到磁盘"到"整段会话摘要"的五级回收体系**

导语：会话跑久了总会撞上上下文墙。但"压缩"这个词掩盖了太多东西：把 500KB 日志写进文件只留个路径，和让另一个模型把前 50 轮总结成一段话，这是完全不同的两件事。ClaudeCode 至少有五层机制，触发顺序、粒度、代价、要不要额外花一次 LLM 调用，各不相同。

### 核心回答
> **不存在"一个 compact"。存在的是一条按代价递增排列的回收流水线：先卸载（写磁盘留路径，零信息损失）→ 再 snip / 清理旧工具结果正文（确定性变换，不调 LLM，损失原始输出）→ 再局部区间折叠（调 LLM，损失细节）→ 最后整段会话摘要（调 LLM，损失最大，释放最多）。harness 永远优先用便宜的那层，只有顶不住了才往下掉一级。而 Codex 走了另一条路：不等结果变旧再回头清理，而是在工具结果第一次入库时就截断——这对 prompt cache 更友好。**

### 与已有章节的增量
- **q3（超长 bash 输出怎么处理）**：只讲**单个工具输出的截断阈值与方向**。q11 的第一层（卸载到磁盘 + `applyToolResultBudget` 总预算）和它相邻，写作时应**明确说"单条工具输出的截断细节见 q3"，本章只讲它在流水线里的位置和为什么排在最前**。
- **q4（压缩 prompt 长什么样）**：只讲 **autocompact 的 prompt 原文**。q11 讲的是**触发阈值、流水线位置、压缩后如何拼回、压缩本身失败了怎么办、对缓存的破坏**——prompt 原文一律链到 q4，不重复。
- q11 独有（md 里最有价值、站点完全没有的部分）：
  - **五层的分级与触发顺序**（含源码注释解释的"为什么 budget 必须在 microcompact 前面"）
  - **cached microcompact**：不改本地历史、只编辑服务端缓存视图 —— 这是全站最反直觉的一个机制
  - **time-based microcompact**：等缓存冷了再动手
  - **"清几轮"其实是按 tool result 个数 FIFO，不是按对话轮次**
  - **信息丢失的六层兜底**，尤其是"在 system prompt 里叫模型提前把重要结论写进回复"
  - **Codex 的对应物与不对应之处**

### 详细大纲

**0. 先立流水线（用本地源码，不要用 md 的函数名）**
- 直接用 `claudecode-src/src/query.ts:365-430` 的真实顺序（见本文 §0.2）
- 引用那段"为什么 budget 在 microcompact 之前"的源码注释（`query.ts:368-372`）——**cached MC 只看 `tool_use_id` 从不看 content，所以两层能干净地叠加**
- 提醒读者：`services/compact/` 目录下有 15 个文件，本章讲主干的 5 层，其余（`reactiveCompact` / `sessionMemoryCompact` / `postCompactCleanup` / `grouping`）点到为止

**1. 第一层：单个超大 tool result 卸载到磁盘**
- 500KB 的 Bash 日志不会全塞进消息，而是写进会话的 tool-results 目录，消息里替换成 `<persisted-output>` + 文件路径 + **前 2000 bytes 预览**（md:1842-1867）
- 这层**不是 LLM 摘要，是 offload/persist**：完整输出 → 磁盘；上下文 → 路径 + 预览。模型要更多内容时可以 Read/Grep 那个文件（md:1871-1873）
- 每个工具可以有自己的 `maxResultSizeChars`；MCP 工具默认最大输出 25,000 tokens、超 10,000 warn（md:1869）
- `applyToolResultBudget()` 是"总预算"版本，并且**会维持替换状态**——避免同一个历史结果时而完整时而被替换，那会破坏 prompt cache 的字节前缀稳定性（md:1992-1994）← 这是"压缩必须为缓存让路"的第一个例子
- 本地锚点：`claudecode-src/src/utils/toolResultStorage.ts`
- → 单条截断的阈值细节链到 **q3**

**2. 第二层：history snip（md 漏掉的一层，本站补上）**
- `query.ts:400` 的 `snipCompactIfNeeded()`，feature flag `HISTORY_SNIP`
- `snipTokensFreed` 会**回传给 autocompact 的阈值判断**（源码注释：`tokenCountWithEstimation` 单独看不到 snip 删了什么，因为它从"受保护尾部"的 assistant 消息读 usage）
- 本地锚点：`claudecode-src/src/services/compact/snipCompact.ts` + `snipProjection.ts`
- ⚠️ 这层 md 里完全没有，写作 agent 需要**自己读源码补写**。这是本章相对 md 的净增量。

**3. 第三层：microcompact —— 清掉旧 tool result 的正文**
- 它处理什么：只动旧的 `tool_use`/`tool_result` 对，**不总结用户消息、不总结 assistant 回答**（md:4531-4574）
- 清理后仍保留：工具名 / 工具参数 / `tool_use_id` / 调用顺序 / 配对关系。删掉的只是正文（md:4562-4572, 3824-3857）
- **不调用 LLM**——确定性结构变换，便宜快，但不是语义无损（md:4576-4588）
- allowlist：只清那些**通常可以重新执行**的工具：FileRead / Shell / Grep / Glob / WebSearch / WebFetch / FileEdit / FileWrite（md:3775-3802）
- **"清以前几轮"是个错问题**（md:3658-3706）：不按用户轮次，按**可清理的 tool-result 个数做 FIFO**。`keepRecent=5` 意味着保留最近 5 个**工具结果**，可能只跨一个 turn，也可能跨十个 turn
- **两条实现路径**（本章高潮）：
  - **A. Cached microcompact（缓存还热）**：不改本地 messages，而是发 `cache_reference` + `cache_edits: delete(...)`，让服务端从缓存视图里删掉那条结果，**同时不让缓存前缀失效**。API 返回 `cache_deleted_input_tokens` 让客户端知道真删了多少（不靠客户端估算）。edits 还要 `pinCacheEdits()` 固定在原来的 user message 位置、**后续请求继续重发**，否则请求结构又变了（md:3546-3593, 5351-5403）
    - 本地锚点（已验证）：`microCompact.ts:108-111`、`:210`、`:300`、`:335`、`:369-372`
    - 源码注释原文：`Does NOT modify local message content (cache_reference and cache_edits are added at API layer)`
    - ⚠️ 证据边界 #4：这看起来是内部 feature-gated 能力，公开 Context Editing 文档说普通清理会让后续缓存失效
  - **B. Time-based microcompact（缓存已冷）**：距上次 assistant 消息很久 → 服务端缓存大概率过期 → 反正下次要重算完整前缀 → 干脆直接把正文换成 `[Old tool result content cleared]`，减少这次要重算的量。源码注释：`the server cache has expired and the full prefix will be rewritten regardless`（md:3595-3626）
    - 默认配置：`{ enabled: false, gapThresholdMinutes: 60, keepRecent: 5 }`，且强制 `Math.max(1, keepRecent)` 至少留一个（md:3628-3648, 3742-3748）
    - ⚠️ 证据边界 #5/#6
  - **C. 都不可用时**：旧的 legacy microcompact 路径已被移除，这一层直接不清理，交给 autocompact（md:3650-3656）
- **本节的思想**：`缓存热 → 用 cache edit 精确删除，保住缓存；缓存冷 → 直接改 prompt，反正不亏。` 这是"压缩 × 缓存"这对矛盾最漂亮的解法。

**4. 第四层：context collapse —— 局部区间折叠（大量标注证据边界）**
- 它填的空档（md:4629-4638）：microcompact 太弱（只能清工具输出，普通消息还在长）；autocompact 太重（一次重写整个历史，细节损失和缓存震荡都大）
- 思路：把连续的旧消息区间（span）交给专门的 context agent 分别总结，近期消息保持原文（md:4639-4656）
- 与 autocompact 的区别：`[局部 span] → summary` × N，而不是 `[大部分旧历史] → 一份全局摘要`。可以**逐段渐进回收**（md:4658-4674）
- staged vs collapsed 两个状态；水位：约 **90% 启动 commit**，约 **95% 进入阻塞主流程的紧急生成**；启用后**主动禁止普通 autocompact**，避免两套机制打架（md:4676-4693，注释来自 `autoCompact.ts`）
- ⚠️⚠️ **证据边界（必须醒目标注）**：本地 `contextCollapse/index.ts` 只有 51 行，`operations.ts` 7 行，`persist.ts` 1 行——**全是 stub**。区间怎么选、摘要 prompt 原文、重叠规则、失败恢复、准确阈值**都无法从源码证明**。只能讲"调用边界 + 状态名 + 注释透露的水位"（md:4695-4710）

**5. 第五层：autocompact —— 重建整个活动上下文**
- 触发阈值（md:4717-4740）：
  ```
  effective window   = 模型 context window − min(maxOutputTokens, 20,000)
  autocompact 阈值   = effective window − 13,000
  ```
  （常量以本地 `autoCompact.ts` 为准；q4 已经给过这组数，此处呼应即可）
- 它**要额外调一次 LLM**。摘要要求保留什么 → **prompt 原文链到 q4**，本章不重复（md:4744-4766）
- compact 后的消息拼回顺序（`buildPostCompactMessages()`，支持 `messagesToKeep`）（md:4808-4825）：
  ```
  CompactBoundary → summaries → messagesToKeep → attachments → hooks
  ```
  再重新注入：当前项目附件 / 计划状态 / Skill 信息 / MCP 与 deferred tool 信息（md:4768-4781）
- 细节：compact 请求前会把图片和文档正文剥离成 `[image]` / `[document]` 占位，防止 compact 请求自己就超窗（md:4781）
- **兜底的兜底**：如果 compact 请求自己太长 → 按 API round 分组，从最旧端删几组再重试。源码明确承认**这是有损的最后手段**，目的是别让用户永久卡在 `prompt too long`（md:4827-4829）
- 对缓存的影响：这是一次**历史重写**，旧 message 前缀缓存基本作废，摘要成为新的缓存起点（md:4831-4843）→ 详见 q12

**6. 三（五）层对比表**
- 直接用 md:4847-4870 的表，加上卸载层和 snip 层：

| 机制 | 粒度 | 调 LLM？ | 主要操作 | 信息损失 |
|---|---|---|---|---|
| offload / toolResultBudget | 单条工具输出 | 否 | 写磁盘 + 留路径与预览 | 几乎无（可 Read 回来） |
| history snip | 历史片段 | 否 | 结构性裁剪 | 视实现 |
| microcompact | 单个旧 tool result | 否 | 删正文 / 编辑缓存视图 | 原始工具输出丢失 |
| context collapse | 连续消息区间 | 是 | 区间替换为摘要 | 区间只剩摘要 |
| autocompact | 整个活动窗口 | 是 | 建 boundary + 全局摘要 | 最大，但释放最多 |

**7. 会不会丢信息？会。那怎么兜底？**
- 诚实的回答（md:3750-3771）：**会丢**。`npm test` 输出 30,000 tokens，第 18,532 行有个关键堆栈——清掉之后模型无法凭空知道
- 六层兜底（md:3773-3932）：
  1. **allowlist**：只清"通常可重建"的工具结果（但"可重建"不是绝对的：文件可能变了、shell 有副作用、网页会更新、临时进程输出不可复现）
  2. **保留最近 N 个**（最旧先清，至少留一个）
  3. **保留调用结构**：模型仍知道"跑过 `npm test`、命令是什么、发生在会话哪个位置"，只是不知道正文
  4. **在 system prompt 里叫模型提前记账**：`When working with tool results, write down any important information you might need later in your response…`，并告诉模型"最近多少个结果一定会保留" ← **这是最重要的语义兜底：harness 用 prompt 让模型配合自己的压缩策略**
  5. **重新执行工具**（但模型可能根本不知道自己漏了什么）
  6. **cached microcompact 路径下本地 canonical history 不变**——本地事实源还在，只是模型看不见了
- 它保证什么 / 不保证什么（md:3934-3968）：保证协议结构不坏、最近工作集还在、关键事实有机会被提升、大部分删掉的可重新获取、本地事实源尽量保留；**不保证**旧日志里每个细节都还在模型上下文里
- 三态图（md:3970-4020）：正常 / 缓存热+cached MC / 缓存冷+time-based MC，三种情况下「本地历史 / 服务端缓存视图 / 模型上下文」三者的差异 ← **强烈建议画成图**

**8. Codex 有对应物吗？——有相似目标，不是一一对应**
- **对应 microcompact 的**：`FunctionCallOutput` truncation。`ContextManager` 在工具输出**第一次进入活动历史时**就按模型的 `TruncationPolicy` 截断（`record_items → process_item → truncate_function_output_payload`）（md:4877-4907）
  - 哲学差异（本节题眼）：
    ```
    Claude：完整结果先进历史 → 以后变旧 → 再回头清正文
    Codex ：结果刚进 ContextManager → 立刻按预算截断 → 此后一直是这个截断版本
    ```
  - **Codex 的做法对 prompt cache 更友好**，因为它不会在数轮之后回头修改已经缓存过的历史内容（md:4923）
  - Codex 送模型前还会：补齐缺失的 call output / 移除孤立 output / 模型不支持图片时剥离工具图片（md:4909-4917）
- **对应 context collapse 的**：客户端**没有**同构物（md:4927-4940）。最接近的是 Responses API 服务端的 `context_management: [{type: "compaction", compact_threshold: 200000}]`——超阈值后服务端在同一次 response stream 里自动产出一个 **opaque compaction item**（md:4942-4979）
  - 相似：都能在长任务中途回收、都由一个压缩条目承接旧信息
  - 不同：Claude 的是客户端管理的、可见的多个 span summary；Responses 的是服务端产的**不透明** item，客户端不控制怎么分段
- **对应 autocompact 的**：最明确。Codex 两条路径（md:4983-5023）
  - 本地/inline LLM 摘要：向模型发 summarization prompt → 取最后一条 assistant 摘要 → 构建 replacement history（最近用户消息约 **20,000 token 保留预算**，倒序选取，超预算截断最后一条，summary 放历史末尾）→ `replace_compacted_history()`
  - 远程 `/responses/compact`：服务端返回新的 canonical compacted window。**OpenAI 官方要求：把返回值当作下一次请求的完整新上下文使用，不要自行拆解或进一步裁剪**（因为它可能不只包含 compaction item，还包含必须保留的历史条目）
  - Codex 同样支持手动 `/compact`、自动 compact、**turn 开始前 compact** 和 **工具循环中的 mid-turn compact**（md:3163-3191）
  - 源码警告：长 thread 多次 compact 后准确性可能下降
  - 本地锚点（比 md 更全）：`codex-src/codex-rs/core/src/compact.rs`、`compact_remote.rs`、`compact_remote_v2.rs`、`compact_token_budget.rs`、`compact_model_fallback.rs`、`context_manager/history.rs`
- **总图**（md:5050-5070）：
  ```
  Claude Code                     Codex
  ─────────────────────────       ─────────────────────────
  tool result   → microcompact    tool result  → 入 history 时 truncation
  局部 spans    → context collapse 局部 spans   → 无明确同构客户端机制
  整个 active   → autocompact      整个 active  → local / remote compact
                                   服务端长推理 → context_management compaction
  ```
- 一句话差异（md:5068-5070）：
  > Claude Code 在尝试建立"工具结果清理 → 局部区间折叠 → 全局摘要"的三级回收体系；Codex 更像"工具输出入库时截断 + 必要时整体 replacement-history compaction"，再由服务端 compaction 补充长任务中的自动回收。

### md 行号映射
| 小节 | md 行号 |
|---|---|
| 三层机制 + 顺序 | 1838-1994 |
| 压缩流水线（旧版） | 971-1046 |
| microcompact 详解 | 4531-4616 |
| cached vs time-based | 3485-3656, 5351-5403 |
| "清几轮" | 3658-3748 |
| 信息丢失与六层兜底 | 3750-4020 |
| context collapse | 4619-4710 |
| autocompact | 4713-4844 |
| 三者对比表 | 4847-4870 |
| Codex 对应物 | 3102-3217, 4873-5070 |

### 建议配图（SVG）
1. **五级回收流水线图**（招牌图）：一条从上到下的漏斗，五个台阶，每级标注「粒度 / 调不调 LLM / 信息损失 / 何时触发」。左侧标出 `query.ts` 的真实调用顺序与行号。
2. **cached microcompact 三视图**（最反直觉、最值得画）：三列——「本地 canonical history」「发给 API 的内容 + cache_edits」「服务端缓存视图」。本地那列完整无缺，服务端那列有一条被划掉，中间那列是一个 `delete(cache_reference)` 指令。配文"本地不动，只改服务端看到的"。
3. **热缓存 / 冷缓存两条路径决策图**：一个菱形判定"距上次 assistant 消息 > 60min？"，两条分支通向 cache-edit 和直接改写。
4. **"清几轮"澄清图**：一条按时间排的 tool result 序列（#1…#7），跨 3 个用户 turn；`keepRecent=5` 的切割线落在 #2 和 #3 之间，**明显不与 turn 边界对齐**。这张图专治"保留最近 5 轮"的误解。
5. **三态对照图**（md:3970-4020）：正常 / cached MC 后 / time-based MC 后，三种状态下「本地历史 / 服务端缓存 / 模型上下文」的三列差异。
6. **CC vs Codex 回收策略对照图**：Claude"先进后清"（结果完整入历史，后来被清空）vs Codex"入库即截"（进历史时就是截断版，此后不变）。用两条时间轴表现。

### 交叉链接
- q3（单条工具输出的截断阈值——本章第一层的细节）
- q4（autocompact 的 prompt 原文——本章第五层的细节）
- q12（压缩如何破坏缓存 / cached microcompact 的缓存视角）
- q9（compact 后的 active context 怎么拼回请求）
- 组件页 05-context-state、06-error-recovery

---

## 五、q12 · `q12-prompt-cache-engineering`

### 标题
**为了让几万个 token 不被重算，harness 到底做了多少事？——prompt cache 工程全解**

导语：每一轮都重发整段历史，听起来很浪费。但真正的账不是算在带宽上，而是算在**服务端要不要重新 prefill 那几万个 token**。围绕"让前缀保持字节级稳定"这一个目标，ClaudeCode 做到了给 system prompt 划分缓存层、把 TTL 锁死在会话里、给缓存打诊断器的地步。

### 核心回答
> **一切都源于一条规则：prompt cache 是严格前缀匹配，顺序是 `tools → system → messages`。于是整个 harness 的上下文设计变成了一道排序题——最稳定最贵的放最前，最易变的放最后。CLAUDE.md 为什么不进 system？因为它天天变，放前面会天天击穿缓存。MCP 为什么要 defer loading？因为 tools 是最靠前的一层，动它代价最大。两家的哲学分岔：ClaudeCode 显式控制（自己打断点、划 scope、定 TTL、编辑缓存、还写了个 cache-break 诊断器），Codex 自动匹配（保持前缀稳定 + 一个 `prompt_cache_key` 做路由，剩下交给服务端）。**

### 与已有章节的增量
- **q1** 提到"缓存前缀"和 CLAUDE.md 的注入位置，但是作为**请求组装的副产品**顺带说明。
- **q2** 提到"字节稳定性与缓存"，但是站在**工具 schema** 的视角。
- **q12 是全站唯一一章把缓存本身当作主题**：四种被混称为"缓存"的东西的区分、显式 vs 自动两种哲学、缓存的**构造 → 稳定化 → 编辑 → 监控 → 异常解释**全链路。q1/q2 里那些点在这里被重新组织成一个体系，并补上 q1/q2 完全没有的：TTL 锁定、cache-break 诊断器、`prompt_cache_key`、`previous_response_id`、Responses Lite。
- 写作纪律：讲到 system prompt 分段和 tool schema 时，**行号一律链回 q1/q2**，本章只讲"它为什么被切成那样"。

### 详细大纲

**1. 先分清四种"缓存"（本章的清场动作）**
md:5095-5116。这四样东西在两个项目里都被叫做缓存，但完全不是一回事：

| # | 名字 | 是什么 | 省什么 |
|---|---|---|---|
| 1 | Prompt / KV prefix cache | 重复前缀不重新 prefill | **模型算力**（最接近你说的 KV cache） |
| 2 | Response continuation state | `previous_response_id` 接着上次的 response | 网络传输 + 服务端状态重建 |
| 3 | Transport cache | 复用 WebSocket / TLS 连接、sticky routing | 建连延迟 |
| 4 | Local state cache | 内存 history、JSONL、SQLite、`memoize` | 本地 IO / 重复计算 |

- 关键澄清：对客户端公开的契约叫 **prompt cache**，底层是不是标准 Transformer KV 张量属于服务端实现细节（md:3495, 5091）
- 三者可以同时发生也可以分别失效：WebSocket 还活着，但 tools 改了 → 连接可用、`previous_response_id` 不可用、完整请求仍可能部分命中 prompt cache（md:5694-5700）
- 反向澄清：**"SQLite 里查得到旧 message" ≠ "模型 KV cache 还在"**。本地历史能存几个月，服务端 prompt cache 可能几分钟就淘汰了（md:5737-5762）

**2. 那条决定一切的规则**
- 缓存前缀顺序：`tools → system → messages`（md:526-532, 5123-5133）
- `cache_control` 所在位置的含义：**从最前面开始到这个 block 为止，形成一个可复用前缀**
- Anthropic 默认 TTL 5 分钟，也支持 1 小时
- 推论（整章的中心论点）：**内容按"变化频率"排序，越稳定越靠前。** 一切设计决策都是这条规则的推论。

**3. ClaudeCode：显式控制**

*3.1 system prompt 被刻意切成缓存层*
- `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 把"跨用户可缓存的静态前缀"和"会话相关的动态尾部"切开（q1 已给行号，此处只讲动机）
- `splitSysPromptPrefix()` 的三条路径（md:5165-5196）：
  - A. Global-cache 模式：attribution header 不缓存 / identity 不缓存 / **静态 system → global scope** / 动态 system 不缓存
  - B. 有 MCP 等情况跳过 global cache：identity 与其余 system → **org scope**
  - C. 默认/第三方 provider：同 B
- 只有 `cacheScope !== null` 的块才真正挂 `cache_control`（md:5198-5212）
- 一句话：**cwd、环境、会话状态这些易变内容，绝不能污染前面的稳定缓存。**

*3.2 TTL 和 feature flag 必须"锁定"在会话里（极其精彩的细节）*
- `getCacheControl()` 可以返回 `{type: 'ephemeral', ttl: '1h', scope: 'global'}`，但**是否用 1h TTL 不是每轮重新判断的**——用户 eligibility 和 allowlist 被**锁存在 session state 里**（md:5216-5240）
- 为什么：即使文本一模一样，`{type: ephemeral}` 和 `{type: ephemeral, ttl: 1h}` **缓存配置不同也可能成为不同的缓存键**。源码注释直说：这种 mid-session TTL flip 会打坏约**数万 token** 的服务端前缀缓存
- 同样的思想用在 beta headers 上：某些动态 beta 一旦在会话中启用就 **sticky-on**，避免中途开关改变缓存键（md:5242）
- **这是"字节稳定性"这条戒律最极端的体现：连一个可选字段的有无都不敢在会话中途变。**

*3.3 message 级：每个请求恰好一个断点*
- 源码注释：`Exactly one message-level cache_control marker per request.`（md:5246-5254）
- 普通请求打在最后一条消息；fire-and-forget fork（`skipCacheWrite`）打在**倒数第二条**——因为倒数第二条是它和主会话共享的最后前缀位置，**避免 fork 把自己的尾巴写进缓存**（md:164-168, 5254）
- 多轮时 marker 不断向后移动；旧缓存不是被"移动"了，而是**新的更长前缀被写入**，旧前缀在 TTL 内仍可供分叉/重试使用（md:5256-5272）

*3.4 tools 是缓存层级里最靠前的一层——所以最不能碰*
- 加一个工具、改一个 schema 字段名、甚至**只是改变工具顺序**，都会让最前面的 tools 层失配，后面的 system 和 messages 也就跟着废掉（md:4221-4263）
- 源码里的一个细节能说明他们多在乎这个：添加 advisor server tool 时，**把它放在已有 tool schema 的缓存标记之后**，注释明确说这样切换 advisor 时只扰动较小的尾部，而不是打坏较大的工具前缀（md:5306）
- 这就是 **MCP defer loading 的真正动机**：不只是省 context，更是**减少工具前缀的频繁变化**（md:5308）→ 细节链到 q2

*3.5 修改 CLAUDE.md 会怎样*
- CLAUDE.md 在 `messages` 的很靠前位置 → tools/system 层仍可命中，但**从 CLAUDE.md 变化处开始，后面的消息级前缀全部失配**（md:1236-1283, 5312-5347）
- 精确说法：**不是"整个缓存被清空"，而是"最长可匹配前缀缩短了"**
- 旧缓存不会被立即删除，它还在，只是新请求用不上；服务端从第一个不同点开始重算并建立新缓存（md:1277）
- 呼应 q9 的 memoize 陷阱：**正因为改了不生效，反而"保护"了缓存**——这个黑色幽默值得写出来
- 一句话戒律（md:1283）：**频繁变化的内容放得越靠前，对缓存越不友好。**

*3.6 压缩如何破坏缓存（q11 的镜像）*
- cached microcompact：本地不动、只发 `cache_edits: delete(cache_reference)`，尽量保住其余前缀；`consumePendingCacheEdits() → 插到对应 user message 位置 → pinCacheEdits() → 后续请求继续在原位置重发`（**因为 edit 的位置本身也成了缓存结构的一部分，下一轮消失了结构又变了**）（md:5351-5392）
- time-based microcompact：缓存本来就冷了，直接改 prompt 反而省事（md:5394-5403）
- autocompact：一次**历史重写**，`compact 前 cache prefix ≠ compact 后 cache prefix`，摘要成为新的缓存起点（md:5407-5433）
- → 机制细节全部链到 **q11**，本章只讲缓存后果

*3.7 ClaudeCode 甚至写了个 cache-break 诊断器（本章的压轴）*
- `promptCacheBreakDetection.ts`（本地已确认存在：`claudecode-src/src/services/api/promptCacheBreakDetection.ts`）
- `recordPromptState()` 记录客户端能观察到的所有潜在缓存键因素（md:5439-5455）：system 文本 / tool schemas / cache_control scope 与 TTL / model / fast mode / global cache strategy / beta headers / effort / extra body parameters
- 分别对 **system、tools、完整 cache-control 配置**做 hash；前后不同就能解释为什么命中率掉了
- 响应回来后比较本轮与上轮的 cache-read token：**下降超过 5% 且绝对下降超过 2,000 tokens → 判定可能发生 cache break**（md:5457-5463）
- `notifyCompaction()`：compact 后清空 cache-read baseline，**避免把"compact 导致的正常下降"误报为异常**（md:5435）
- 还会区分「5min/1h TTL 到期」和「客户端内容变化」两种原因
- 结论（md:5467-5477）：ClaudeCode 的缓存不是"顺手挂几个字段"，而是一套完整的 **构造 → 稳定化 → 编辑 → 监控 → 异常解释** 体系

**4. Codex：自动匹配 + 会话路由**

*4.1 自动 prompt cache*
- OpenAI Prompt Caching **自动检测重复前缀**，Codex 一般不在每个块上显式标 `cache_control`（md:5481-5502）
- 门槛：prompt ≥ **1,024 token** 才走缓存；usage 里用 `cached_tokens` 报告读取量
- 可缓存前缀不只是文本：**消息、图片、工具定义、结构化输出 schema 都算**

*4.2 `prompt_cache_key` = thread_id*
- 源码（md:5506-5524）：
  ```rust
  fn prompt_cache_key(&self) -> String {
      self.prompt_cache_key_override.clone()
          .unwrap_or_else(|| self.state.thread_id.to_string())
  }
  ```
- **它不是"给我取回 ID=abc 的 KV cache"**，而是"这些请求属于同一个缓存桶，请尽量路由到持有相关前缀缓存的节点"（md:5528-5538）
- 关键推论：`相同 prompt_cache_key + tools 不同 ≠ 缓存一定命中`（md:4255-4263）。cache key 只帮路由，**不能让不同的 prompt 被当成相同内容**
- 本地锚点：`codex-src/codex-rs/core/src/client.rs:255, 323, 340`

*4.3 turn 内的 `previous_response_id` 续接*
- turn-scoped `ModelClientSession` 保存：最后一份完整请求 / 最近 response ID / WebSocket 连接 / `x-codex-turn-state` sticky-routing token（md:5579-5592）
- 触发条件（`responses_request_properties_match()`）：model / instructions / tools / tool_choice / parallel_tool_calls / reasoning / store / stream / include / service_tier / prompt_cache_key / text configuration **全部相等**，且新 input 是旧 input 的严格前缀延伸（md:5626-5647）
- 官方文档说明：连接本地会缓存最近的 response 以支持低延迟 continuation；**若该 response 已不在缓存中，客户端应退回传完整 input**（md:5622）
- 例子：`tools = [shell, apply_patch]` → 下一次 sampling 临时多了个 `mcp__github__get_issue` → 增量路径直接放弃，回退完整请求（md:4336-4363, 5649-5665）
- → 与 q9 §5 呼应，q9 讲"它是什么"，q12 讲"它和 prompt cache 是两码事"

*4.4 WebSocket 复用 ≠ prompt cache（必须讲清）*
- md:5669-5700 的三分法：
  ```
  复用 WebSocket           = 少一次连接建立
  复用 previous_response_id = 复用服务端 response state
  命中 prompt cache        = 少做重复 prefill/KV 计算
  ```

*4.5 `store: false`*
- 正常 OpenAI provider 的请求通常用 `store: false`——**Codex 不把服务端的持久 conversation object 当成本地 thread 的权威存储**，本地 rollout 和活动历史仍是主状态；相同前缀主要靠 prompt cache 加速（md:2818-2832）

**5. 一个必须破除的误解：tools 写在 JSON 最后，是不是每轮都会被"推到后面"？**
- 用户的原问题（md:4046）
- 答案：**JSON 字段排列 ≠ 模型 token 的严格排列**（md:4064-4102）。把字段顺序换成 `{tools, input, instructions, model}` 语义完全相同；服务端按 schema 解析后再编译成模型内部的 prompt 表示
- **反例实锤：Responses Lite**（md:4367-4409）——Codex 的 `responses_lite` 路径甚至把工具定义转换成一个 `AdditionalTools` **developer item，splice 到 `input` 的最前面**：
  ```
  input[]
  ├── developer: AdditionalTools      ← 工具跑到 input 里、而且是第一条
  ├── developer: base instructions
  ├── project context
  └── U1 / A1 / U2
  ```
  → 说明"tools 在 JSON 最后"根本不是一个可靠的心智模型；**不同传输模式可以用完全不同的方式编码工具**
- 正确的看法（md:4432-4458）：
  ```
  Request identity/configuration:  model / instructions / tools / reasoning / cache key   ← 稳定
  Conversation sequence:           input[]                                                 ← 不断追加
  ```
- ⚠️ 证据边界 #8：内部 token 序列是 OpenAI 服务端实现细节，官方没承诺可由 JSON 字段顺序推导。**能确定的只是：工具定义属于缓存匹配内容，一致就能复用，变了就可能失配。**

**6. 两家核心差异大表**
直接用 md:5766-5780（维度：启用方式 / 缓存定位 / 稳定路由 key / system 分层 / message 策略 / 同 turn 增量续接 / 工具变化影响 / 清旧 tool result / compact 后 / 缓存诊断）

**7. 一个完整例子走一遍**
md:5783-5887：CC 的 Request 1 / Request 2 逐块标 cache hit；四种扰动（改 tools / 只改 CLAUDE.md / cached microcompact / autocompact）分别打到哪一层。然后是 Codex 的 Turn1-Sampling1 / Sampling2 / Turn2。

**8. 收尾金句（md:5890-5905）**
```
Claude Code：客户端精确设计"哪里是缓存边界"，并主动维护、编辑和诊断这些边界。
Codex：客户端保持 thread key 和请求前缀稳定，让服务端自动做 prompt caching；
       同一 turn 内再叠加 previous_response_id 增量续接。
```
> 两者最终遵守同一条原则：**把最稳定、最昂贵的内容放在逻辑前缀；把经常变化的 user prompt、tool result 和动态状态尽量放在后缀。只要前缀不变就复用；一旦中间位置变化，只能复用变化点以前的最长相同前缀。**

### md 行号映射
| 小节 | md 行号 |
|---|---|
| 四种缓存 | 3495, 5091-5116, 5669-5700, 5737-5762 |
| 前缀规则 | 526-534, 957-967, 5119-5163 |
| system 切缓存层 | 5165-5212 |
| TTL / beta 锁定 | 5216-5242 |
| message 断点 | 164-168, 5246-5272 |
| tools 是最前层 | 4148-4263, 5275-5308 |
| CLAUDE.md 与缓存 | 1236-1283, 5312-5347 |
| 压缩对缓存的影响 | 3497-3542, 5351-5433 |
| cache-break 诊断器 | 5435-5477 |
| Codex 缓存 | 2818-2832, 4267-4294, 5481-5700 |
| tools 位置误解 / Responses Lite | 4046-4144, 4367-4494 |
| 对比表 / 例子 / 金句 | 5766-5905 |

### 建议配图（SVG）
1. **缓存前缀链图**（招牌图）：一条竖直的 token 流 `tools → system(static) → system(dynamic) → CLAUDE.md → U1 → A1 → U2`，左侧标"越往上越稳定/越贵"，右侧用四支箭头分别指出四种扰动（改 tools / 改 CLAUDE.md / TTL flip / autocompact）各自从哪一层开始击穿。**一张图讲完整章。**
2. **四种"缓存"辨析图**：四个盒子，各自标"省的是什么"，用不同颜色。中间画一条分割线，只有第 1 个在"模型算力"侧。
3. **Request 1 → Request 2 的 cache hit 逐块着色图**（基于 md:5783-5808）：绿=hit、黄=新算、红=失配。
4. **cache-break 诊断器工作图**：`recordPromptState()` 采集 9 类因素 → 三个 hash（system/tools/cache-control）→ 响应回来比对 cache-read token → `下降 >5% 且 >2000 tokens` 触发告警；旁边一条 `notifyCompaction()` 支线标"这类下降是预期的，不报警"。
5. **Responses Lite 反例图**：左边"你以为的"（tools 在 JSON 最后），右边"实际可能的"（AdditionalTools 作为 developer item 排在 input 第一条）。
6. **显式 vs 自动 两种哲学对照图**：CC 一侧画出手动打的一个个断点标记；Codex 一侧画出一个 `prompt_cache_key` 标签 + 服务端自动比对前缀。

### 交叉链接
- q1（system 分段与 CLAUDE.md 注入的字段级细节）
- q2（tool schema 的字节稳定性、defer_loading）
- q11（压缩机制本身；cached microcompact 的实现）
- q9（为什么每轮都要全量重发）
- 组件页 05-context-state、03-tool-registry

---

## 六、q13 · `q13-tool-mcp-skill`

### 标题
**Tool、MCP、Skill 到底有什么区别？——三种"扩展 agent 能力"的方式，其实在完全不同的层**

导语：这三个词经常被并列着提，好像是三种可以互相替代的插件。但只要看一眼它们**最终变成上下文里的什么东西**，就会发现它们根本不在一个层级上：一个变成 `tool_result`，一个也变成 `tool_result`（只是执行后端在别的进程里），还有一个压根不产生 `tool_result`——它变成一段注入的指令。

### 核心回答
> **`Tool = 能做什么`（可执行函数，模型直接生成调用参数）；`MCP = 外部能力怎么接进来`（一个供应与通信协议，它注册进来的东西对模型而言仍然只是普通 tool）；`Skill = 应该如何组织这些能力完成一类任务`（一包提示词与工作流，它不执行任何东西，它只是被展开成消息注入会话）。判别法只有一个：看它最终在上下文里留下什么——前两者留下 `user/tool_result`，第三者留下一条指令消息。**

### 与已有章节的增量
- **q2（工具注册表以何种形式告诉 LLM）**：讲的是 **schema 怎么上线**——JSON Schema 长什么样、走 `tools` 字段、`defer_loading`、字节稳定性。它是"wire format"视角。
- **q13 讲的是语义分层**：这三种扩展机制**在概念上处于不同的层**，以及**harness 内部的运行时注册表 vs 发给模型的 `tools[]` 投影**这组对偶。
- q13 独有：MCP Resource / MCP Prompt / Elicitation（MCP 不只提供 tools）、Skill 的两种触发方式与"何时才进上下文"、Codex 的 Plugin/App 层、三者协作的完整实例。
- 写作纪律：schema 的字段、`defer_loading` 的实现细节一律链到 q2。

### 详细大纲

**1. 先分清：运行时注册表 vs 模型可见的投影（本章的基础对偶）**
- harness 内部的真 Tool 对象（md:2004-2019）：
  ```ts
  Tool { name, description, inputSchema, isConcurrencySafe(), call(),
         mapToolResultToToolResultBlockParam(), maxResultSizeChars, ... }
  ```
  它包含**真正的执行代码、权限规则、并发规则、结果格式化**
- 发给模型的 `tools[]` 是它的**模型可见投影**（md:2021-2047）：只有 `name / description / input_schema`
- 模型只看得到"工具叫什么、什么时候用、参数长什么样"，**看不到实现**（md:2039-2064）
- 一句话：
  ```
  运行时 Tool registry  ──投影──▶  API tools[]
  ├── 执行实现                     ├── name
  ├── 权限规则                     ├── description
  ├── 并发规则                     └── input_schema
  └── 结果格式化
  ```
- **这个对偶是理解 MCP 的钥匙**：MCP 改变的只是左边（执行后端），右边完全不变。

**2. 总表**
直接用 md:2068-2074，这张表是全章骨架：

| 概念 | 本质 | 模型如何触发 | Harness 做什么 | 最终进入上下文的东西 |
|---|---|---|---|---|
| Built-in Tool | 内置可执行函数 | `assistant/tool_use` | 本地调用实现 | `user/tool_result` |
| MCP Tool | 外部 MCP server 提供的可执行函数 | **同样是** `assistant/tool_use` | 通过 MCP client 请求 server | `user/tool_result` |
| Skill | 一包可复用的提示词与工作流 | `/skill` 或通用 `Skill` 工具 | 加载并展开 `SKILL.md` | **Skill 指令消息** |
| MCP Resource | 外部可读取资源 | 用户 `@resource` 或资源读取工具 | 从 MCP server 获取 | attachment / message 内容 |
| MCP Prompt | MCP server 提供的提示模板 | `/mcp__server__prompt` | 获取并展开 prompt | 直接注入 conversation |

**最后一列是全表的题眼**——写作时要点破：**分类的依据不是"它是什么"，而是"它最终在上下文里变成什么"。**

**3. Built-in Tool：最直接的函数调用**
- 调用链（md:2089-2108）：`LLM tool_use{name:"Read"} → 找到本地 ReadTool → 权限检查 → 执行 → 格式化 → user/tool_result`

**4. MCP：不是"另一种调用格式"，而是外部供应协议**
- 关键澄清（md:2110-2126）：**MCP 不是与 Tool 平行的另一种模型调用格式**。它更像"外部系统通过统一协议，把工具注册进 harness"
- 从模型视角，`mcp__github__get_issue` 就是个普通 tool，`tool_use` 格式一模一样（md:2126-2138）
- 区别只在**执行后端**（md:2140-2158）：
  ```
  Built-in Read    → 调本进程的 TypeScript 函数
  MCP GitHub tool  → MCP client → HTTP/stdio → MCP server → GitHub API → MCP response
  最后两者都变成 → user/tool_result
  ```
- **MCP 不只提供 tools**（md:2176-2180）：还有 Resources（作为附件引入）、Prompts（作为 slash command 展开）、Elicitation（执行中请求用户补充表单或授权）
- **defer loading / Tool Search**（md:2162-2174）：会话启动只给 MCP server 的简要说明 + 工具搜索能力；真正需要时模型调 ToolSearch → 找到相关工具 → **相关 schema 才进入上下文**
  - 双重动机：省 context **+ 保住工具前缀的缓存稳定性** → 缓存动机链到 **q12**，schema 机制链到 **q2**
  - 输出控制：MCP 工具默认最大输出 25,000 tokens、超 10,000 warn；还能通过元数据声明自己的结果大小上限（md:1869）→ 链到 q3/q11

**5. Skill：它不执行任何东西**
- `SKILL.md` 的形态（md:2184-2199）：frontmatter（`name` / `description` / `allowed-tools`）+ 一段编号的工作流
- 它描述的是（md:2203-2210）："什么时候该启用这套知识 / 任务按什么步骤做 / 优先注意什么 / 可以用哪些已有工具"
- **关键机制**（md:2212）：平时只把 Skill 的**名称和 description** 放进上下文；真正调用时，**完整渲染后的 `SKILL.md` 才作为一条消息进入会话，并在后续会话中保留**
  - 这是一种"渐进式披露"，和 MCP defer loading 是同构的省 context 策略 —— 值得点破这个共性
- 两种触发（md:2214-2224）：用户手动 `/fix-issue 123`；或模型自动 `assistant → Skill(fix-issue 123)`（通过通用 `Skill` 工具；权限规则可以允许/拒绝具体 Skill）
- 加载后，模型再按 Skill 指令去调**已有的**工具（md:2226-2240）：
  ```
  Skill(fix-issue) → 加载工作流说明 → mcp__github__get_issue → Read/Grep → Edit → Bash(test)
  ```

**6. 一句话三分法（本章金句，md:2242-2248）**
```
Tool  = 能做什么
MCP   = 外部能力怎么接进来
Skill = 应该如何组织这些能力完成任务
```

**7. 一个三者协作的完整例子**
md:2250-2302 的 8 步（用户说"修复 GitHub issue #123 并提交 PR"→ Skill 被发现 → SKILL.md 展开进会话 → MCP tool 取 issue → built-in tools 改代码 → MCP tool 建 PR → 总结），最后归位：
```
Skill   = 工作流程的大脑说明书
MCP     = GitHub 外部连接通道
Tools   = 实际执行动作的函数接口
Harness = 负责流解析、权限、调度、执行、回填和下一轮 API 调用
```

**8. Codex 侧：同一套三分法，不同的名字**
- Tool（md:3279-3317）：模型可见 `name/description/parameter schema`；运行时 = 执行器 + 权限 + sandbox + 并发 + 结果格式化。例如 `shell_command` / `apply_patch` / `plan/update tool` / dynamic tool。调用链 `FunctionCall → ToolRouter → 执行 → FunctionCallOutput`
- MCP（md:3321-3361）：同样"从模型视角就是普通 ToolSpec，区别在执行后端"；可通过用户级或项目级配置注册 MCP server
- Skill（md:3365-3390）：选中后其指令作为 **injection items** 记录到 conversation，再由模型调用实际工具
- **Codex 多一层：Plugin / App**（md:3405）——可以把 Skill、MCP、连接器或其他能力**打包分发**。这是 CC 没有直接对应物的一层，值得单独指出
- 本地锚点提示：Codex 的 SQLite 迁移里有 `0004_thread_dynamic_tools.sql` 和 `0019_thread_dynamic_tools_defer_loading.sql`——**说明 dynamic tools 和 defer loading 是被持久化到线程状态里的**，这是 md 完全没提到的细节，写作 agent 可以顺着挖一挖，是本章相对 md 的净增量

**9. 收尾：一张"最终落点"决策图**
不要用"它是什么"来分类，用"它最终在上下文里变成什么"来分类：
```
产生 user/tool_result   → 它是 Tool（无论执行后端在本进程还是在 MCP server 里）
展开成注入的指令消息     → 它是 Skill / MCP Prompt
变成 attachment 内容    → 它是 MCP Resource
```

### md 行号映射
| 小节 | md 行号 |
|---|---|
| 运行时注册表 vs 投影 | 1998-2064 |
| 总表 | 2066-2074 |
| Built-in Tool | 2076-2108 |
| MCP | 2110-2180, 1869 |
| Skill | 2182-2240 |
| 三分法金句 | 2242-2248 |
| 完整例子 | 2250-2302 |
| Codex 侧 | 3277-3405 |

### 建议配图（SVG）
1. **「最终落点」分类图**（招牌图）：三条路径从左边的"扩展机制"出发，穿过 harness，最后落进右边的"上下文"里的不同槽位——`user/tool_result` / 注入的指令消息 / attachment。**这张图一眼说清为什么它们不在一个层级。**
2. **运行时注册表 → API tools[] 投影图**：左边一个胖 Tool 对象（含 call() / 权限 / 并发 / 格式化，画成实心），右边一个瘦 JSON（只有三个字段，画成线框），中间一道"模型能看到的边界"墙。
3. **Built-in vs MCP 执行后端对照图**：模型侧完全相同的 `tool_use`（同一个形状），harness 侧分叉：一条走本进程函数调用，一条走 MCP client → stdio/HTTP → 外部 server → 外部 API；两条最后汇合回同一个 `tool_result`。
4. **渐进式披露图**：Skill（只有 name+description 在上下文 → 触发后整个 SKILL.md 进来）与 MCP defer loading（只有 server 简介 → ToolSearch → schema 进来）并排画，点出二者同构。
5. **三者协作时序图**（基于 md:2250-2302 的 8 步）：一条竖直时间轴，标出每一步在上下文里追加了什么类型的条目。

### 交叉链接
- q2（tool schema 的 wire format、defer_loading 的实现）
- q12（为什么 defer loading 对缓存这么重要）
- q3 / q11（MCP 工具输出的大小限制）
- q10（tool_use → tool_result 的执行与回填时序）
- 组件页 03-tool-registry、08-orchestration

---

## 七、写作顺序建议

1. **q9 先写**——它建立术语（Thread / User Turn / Sampling Request、活动上下文 vs 本地 transcript、三种切法），后面四章都依赖这套术语。
2. **q10、q13 可并行**——相对独立。
3. **q11 和 q12 建议同一个 agent 连着写或至少互相通读**——两章是一枚硬币的两面（压缩省上下文 / 缓存省算力 / 压缩会破坏缓存），交叉引用极多，分开写容易打架或重复。
4. 全部写完后统一过一遍交叉链接和 `index.html` 的 deep-dives 列表。

## 八、给每个写作 agent 的硬性要求

1. **回源码验证**。md 是 ChatGPT 基于非官方快照的分析，本地 `claudecode-src/` / `codex-src/` 才是本站的事实基准，且**本地版本比 md 更新**（例如多出 `snipCompact` / `apiMicrocompact` / `reactiveCompact` 等层）。凡是给出的常量、函数名、行号，一律以本地源码为准。
2. **md 里的行号只是"去哪找线索"，不是"引用来源"**。成稿里引用的必须是 `文件:行号`。
3. **证据边界必须显式标注**（见 §0.3 的 9 条），尤其是 context collapse、cached microcompact 的 feature gate、GrowthBook 动态配置这三处。宁可写"公开源码中看不到"，也不要写"没有"。
4. **不重复已有章节**。每章开头的"增量说明"已经写清了边界，遇到重叠内容一句话带过 + 超链接。
