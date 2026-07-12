# Harness 是什么：OpenAI 与 Anthropic 的官方定义

> 整理时间：2026-07-10
> 收录原则：**只采信 OpenAI / Anthropic 自家域名发布的内容**（openai.com、developers.openai.com、anthropic.com、claude.com、code.claude.com）。第三方博客、媒体解读、arXiv 论文一律不收。

---

## 〇、一句话结论

两家对 harness 的定义**高度一致**：harness = **模型之外的那一整套东西**——循环（loop）、工具、上下文管理、编排与护栏。模型是"大脑"，harness 是让大脑能真正干活的"身体和环境"。

差异在**侧重点**：

- **Anthropic** 更强调 harness 是一种**会过期的假设**——它编码了"Claude 目前还做不到什么"，模型变强后这些脚手架会变成负担，所以要定期做减法。
- **OpenAI** 更强调 harness 是**控制平面（control plane）**和一种**新的工程岗位**——人类工程师的工作从"写代码"转向"设计环境、给出意图、提供结构化反馈"。

---

## 一、Anthropic 的定义

### 1.1 最正式的一句定义

来自 [Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence](https://claude.com/blog/harnessing-claudes-intelligence)（2026-04-02）：

> **"An agent harness is the software scaffolding around a model: the loop, tools, context management, and guardrails that turn raw intelligence into a working agent."**
>
> （agent harness 是围绕模型的软件脚手架：循环、工具、上下文管理和护栏——它们把原始智能变成一个能干活的 agent。）

### 1.2 另一个更偏系统视角的定义

来自 [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/engineering/managed-agents)（2026-04-08）：

> **"an agent harness (or scaffold) is the system that enables a model to act as an agent: it processes inputs, orchestrates tool calls, and returns results."**
>
> （agent harness／脚手架，是让模型能够以 agent 身份行动的那个系统：它处理输入、编排工具调用、返回结果。）

同文把 harness 更具体地描述为 **"the loop that calls Claude and routes Claude's tool calls to the relevant infrastructure"**（调用 Claude、并把 Claude 的工具调用路由到相应基础设施的那个循环）。

### 1.3 Anthropic 的核心观点：harness 编码了会过期的假设

这是 Anthropic 论述中反复出现、也最有特色的一点：

> **"harnesses encode assumptions about what Claude can't do on its own"**
>
> （harness 编码了"Claude 自己做不到什么"的假设。）

推论是：模型能力提升后，这些假设会**变质（go stale）**，原本的脚手架会变成 **"dead weight"（死重）**。因此 harness 设计不只是"往上加"，更要**定期问自己"哪些可以拿掉了"**。

《3 Patterns》一文给出的三个模式正是围绕这点：

1. **Use what it already knows** —— 别再喂模型已经内化的东西
2. **Ask what you can stop doing** —— 主动做减法
3. **Carefully set boundaries** —— 该设的边界还是要设

> 同时 Anthropic 也承认 harness 有其正当理由：**"Agent harnesses provide structure around Claude to enforce UX, cost, or security."**（为了 UX、成本、安全而施加结构。）

### 1.4 落到产品：Claude Agent SDK 就是一个 harness

来自 [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)（2025-11-26）：

> Claude Agent SDK 是 **"a powerful, general-purpose agent harness adept at coding, as well as other tasks that require the model to use tools to gather context, plan, and execute."**
>
> （一个强大的通用 agent harness，擅长写代码，也擅长其它需要模型"用工具收集上下文 → 规划 → 执行"的任务。）

官方文档 [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview) 的表述与之呼应：SDK 提供的是 **"the same tools, agent loop, and context management that power Claude Code"**（驱动 Claude Code 的那同一套工具、agent 循环和上下文管理）。

### 1.5 Anthropic 讨论 harness 的其它官方文章

| 文章 | 日期 | 关注点 |
|---|---|---|
| [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | 2025-11-26 | 长时运行 agent 的 harness：initializer agent + coding agent 两段式；用文件与 git 让状态跨 context window 可见；每次只做一个 feature；强制端到端测试 |
| [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 2026-03-24 | 多 agent 架构（planner / generator / evaluator）；context 重置以避免"context anxiety"；**"Find the simplest solution possible, and only increase complexity when needed"** |
| [Agent Harness Design: 3 Patterns](https://claude.com/blog/harnessing-claudes-intelligence) | 2026-04-02 | 核心定义 + 三个"随模型进化而演化"的模式 |
| [Scaling Managed Agents](https://www.anthropic.com/engineering/managed-agents) | 2026-04-08 | 把"大脑"和"手"解耦；harness 的假设会变成 dead weight |
| [A harness for every task: dynamic workflows in Claude Code](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code) | — | 一个任务一个 harness：动态工作流 |

---

## 二、OpenAI 的定义

### 2.1 最正式的一句定义：控制平面

来自 [The next evolution of the Agents SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/)（2026-04）：

> **"the harness is the control plane around the model: it owns the agent loop, model calls, tool routing, handoffs, approvals, tracing, recovery, and run state."**
>
> （harness 是模型周围的**控制平面**：它掌管 agent 循环、模型调用、工具路由、交接（handoffs）、审批、追踪、恢复，以及运行状态。）

这一版 Agents SDK 主打 **"model-native harness"**（模型原生的 harness），配套原生沙箱执行，让 agent 能在受控计算机环境里跨文件与工具工作。

### 2.2 词源：马具

来自 [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)——这是 OpenAI 最集中论述 harness 概念的一篇：

> **"The environment that made reliable code generation possible is called a harness. The word comes from horse tack: the reins, saddle, and bit that channel a powerful but unpredictable animal in a useful direction."**
>
> （让可靠代码生成成为可能的那个"环境"就叫 harness。这个词来自马具：缰绳、马鞍、嚼子——把一头强大但不可预测的动物导向有用的方向。）

这篇文章的背景是 OpenAI 内部一个**五个月的实验**：构建并上线了一个约 **100 万行代码**的生产 beta 产品，**没有一行由人手写**——全部由 Codex agent 生成，PR 也由 agent 开、由 agent 评审、常常由 agent 合并。

由此提出 **harness engineering** 这个概念：

> 人类工程师的重心从"实现代码"转向 **designing environments（设计环境）、specifying intent（明确意图）、providing structured feedback（提供结构化反馈）**。工程团队的首要工作变成了"让 agent 能干有用的活"。

### 2.3 另一个偏"契约"视角的定义

来自 [Build an Agent Improvement Loop with Traces, Evals, and Codex](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)：

> **"the harness is the full contract around the model, including instructions, tools, routing, output requirements, and validation checks."**
>
> （harness 是围绕模型的**完整契约**：指令、工具、路由、输出要求、校验检查。）

这里的用意是：把 harness **显式化**，后续优化就不再局限于"改 prompt 措辞"，而是能针对整个契约去调。

### 2.4 落到产品：Codex harness

来自 [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness/) 与 [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)：

- 所有 Codex 界面（CLI、IDE、云端等）**底层都由同一个 Codex harness 驱动**——即"the agent loop and logic that underlies all Codex experiences"。
- **agent loop** 是 Codex CLI 里的核心逻辑，负责**编排 user、model、tools 三者之间的交互**。
- 除 agent loop 外，Codex harness 还负责：
  - **thread 生命周期与持久化**（创建、恢复、fork、归档 thread，并持久化事件历史）
  - **配置与鉴权**（加载 config、管理默认值、跑 auth flow）
  - **工具执行与扩展**（在沙箱里执行 shell/文件工具，接入 MCP server 和 skills）
- harness 负责提供**结构化上下文**（repo 元数据、文件树、diff、命令输出），并强制执行一套有纪律的 **"done when"** 判定流程。

### 2.5 OpenAI 讨论 harness 的其它官方文章

| 文章 | 关注点 |
|---|---|
| [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) | 词源、100 万行零手写代码实验、harness engineering 作为新工种 |
| [The next evolution of the Agents SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/) | harness = control plane；model-native harness + 原生沙箱 |
| [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness/) | Codex harness 的组件拆解（App Server 架构） |
| [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) | agent loop 的具体展开 |
| [Build an Agent Improvement Loop](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop) | harness = 模型周围的完整契约；用 traces + evals 迭代 harness |
| [Sandbox Agents](https://developers.openai.com/api/docs/guides/agents/sandboxes) | 沙箱执行 |

> 注：OpenAI Agents SDK 的 [Python 文档首页](https://openai.github.io/openai-agents-python/) 本身**并不使用 "harness" 一词**——它讲的是 agents / handoffs / guardrails 三个原语，以及 "a built-in agent loop that handles tool invocation, sends results back to the LLM, and continues until the task is complete"。"harness" 主要出现在 OpenAI 的**博客与 cookbook**里，而非 SDK 参考文档中。

---

## 三、对照总结

| 维度 | Anthropic | OpenAI |
|---|---|---|
| **核心比喻** | **脚手架（scaffolding）** | **马具（horse tack）／控制平面（control plane）** |
| **一句定义** | "围绕模型的软件脚手架：循环、工具、上下文管理、护栏——把原始智能变成能干活的 agent" | "模型周围的控制平面：掌管 agent 循环、模型调用、工具路由、交接、审批、追踪、恢复与运行状态" |
| **包含什么** | loop、tools、context management、guardrails | agent loop、model calls、tool routing、handoffs、approvals、tracing、recovery、run state；（cookbook 版）instructions、tools、routing、output requirements、validation checks |
| **代表产品** | Claude Agent SDK（"通用 agent harness"）、Claude Code、Managed Agents | Codex harness（统一驱动所有 Codex 界面）、Agents SDK（"model-native harness"） |
| **最强调的观点** | harness 编码了"模型做不到什么"的**假设**，会过期、会变成 dead weight → **持续做减法** | harness 是**新的工程学科**："harness engineering"：人从写代码转向设计环境、明确意图、给结构化反馈 |
| **对复杂度的态度** | "找最简单的方案，只在必要时增加复杂度" | 用 traces + evals 形成飞轮，让 Codex 自己去改 harness |

### 共识（两家都同意的）

1. harness ≠ 模型。它是**模型之外**的一切代码、配置与执行逻辑。
2. harness 的**核心是那个 loop**——调用模型 → 路由工具调用 → 把结果喂回去 → 直到任务完成。
3. **上下文管理**是 harness 的一等公民（不是 prompt 的附属品）。
4. harness 质量**直接决定** agent 在长时任务上的成败，其重要性不亚于模型本身。

### 分歧（或者说侧重不同）

- Anthropic 把 harness 当作**一个需要不断被质疑、被削减的临时补丁集合**——因为模型每强一次，你之前的补丁就少一个存在理由。
- OpenAI 把 harness 当作**一个需要不断被建设、被投资的长期基础设施**——它是控制平面，是人类杠杆的落点，甚至是一门新工种。

这两种态度并不真的矛盾：Anthropic 说的是"别让脚手架僵化"，OpenAI 说的是"脚手架本身值得认真工程化"。

---

## 四、来源清单（全部为官方域名）

**Anthropic**
- [Agent Harness Design: 3 Patterns for Harnessing Claude's Intelligence](https://claude.com/blog/harnessing-claudes-intelligence)
- [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/engineering/managed-agents)
- [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- [A harness for every task: dynamic workflows in Claude Code](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code)
- [Agent SDK overview（官方文档）](https://code.claude.com/docs/en/agent-sdk/overview)

**OpenAI**
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [The next evolution of the Agents SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/)
- [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness/)
- [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
- [Build an Agent Improvement Loop with Traces, Evals, and Codex（cookbook）](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)
- [Sandbox Agents（API 文档）](https://developers.openai.com/api/docs/guides/agents/sandboxes)
- [OpenAI Agents SDK（Python 文档）](https://openai.github.io/openai-agents-python/)

---

## 五、关于取证方式的说明（重要）

整理过程中，抓取情况并不一致，如实说明：

- **可直接抓取全文并逐字核对**：`anthropic.com/engineering/*`（三篇）、`code.claude.com/docs`、`openai.github.io/openai-agents-python`。
- **无法直接抓取（Cloudflare 返回 403）**：`openai.com/*`、`developers.openai.com/*`、`claude.com/blog/*` 全部拒绝抓取。这些页面的引文来自**搜索引擎对官方页面的索引摘录**——内容出处仍是官方页面，但我没能打开原页做逐字复核。上文中 OpenAI 的全部引文、以及 Anthropic《3 Patterns》一文的引文，都属于这一类。**如需在正式场合引用，建议手动打开原文核对措辞。**

另需提醒一处**已被排除的错误信息**：网上有第三方文章（如 Milvus 博客）把 harness 的"三大支柱"总结为 *Constraints / Observability / Feedback Loops* 并暗示这是 OpenAI 的官方框架。我在 OpenAI 自家页面上**未能找到这个说法**——它看起来是第三方的归纳。因此本文档没有采用。
