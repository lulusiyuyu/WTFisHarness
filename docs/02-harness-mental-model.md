# Agent Harness 心智模型（在六点框架上的优化版）

> 本文以我自己的六点理解为底稿，对照 [01-harness-official-definitions.md](./01-harness-official-definitions.md) 中 OpenAI / Anthropic 的官方定义做了校准、补强和重组。
> 整理时间：2026-07-10

---

## 〇、先说结论：原框架的判断是对的

原始表述里有一句是整个体系的**承重墙**，值得单独拎出来：

> **"模型不能直接执行工具，必须经过 harness 的校验和路由。"**

这不只是六个要点里的一条，它是**使其余五条得以成立的那个不变量**。把它写成一句话：

> ### 核心不变量：模型只产生**意图**，从不产生**效果**。
>
> The model emits *intent*, never *effect*.
>
> 模型输出的永远只是一个"我想调用 X"的**提议**。这个提议与真实世界之间，永远隔着 harness 这道闸门。

所有东西都是这条不变量的推论：

- 因为意图和效果之间有闸门，所以**权限**才可能存在（闸门可以拒绝）。
- 因为意图和效果之间有闸门，所以**沙箱**才可能存在（闸门可以改写执行环境）。
- 因为意图和效果之间有闸门，所以**追踪**才可能存在（闸门是天然的埋点位置）。
- 因为意图和效果之间有闸门，所以**回放和评测**才可能存在（闸门两侧都可以录制）。

反过来说：**任何绕过闸门的路径，都会同时击穿这四层。** 一个能让模型直接 `eval()` 的工具，不是"一个危险的工具"，而是"harness 在这一刻不存在了"。这条不变量是判断一个 harness 是否成立的试金石，比任何组件清单都更根本。

原文最后那句总结——"harness 是 agent 的运行时、权限层、观测层和评测层"——方向完全正确。下面做的是**校准和补全**，不是推翻。

---

## 一、对照官方定义：原框架恰好漏了三项，而且可以指名

先做一次机械的对账。OpenAI 对 harness 最正式的一句定义是（[The next evolution of the Agents SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/)）：

> "the harness is the control plane around the model: it owns the **agent loop**, **model calls**, **tool routing**, **handoffs**, **approvals**, **tracing**, **recovery**, and **run state**."

把这八项逐个对到原来的六点上：

| OpenAI 官方列举 | 原六点是否覆盖 | 落在哪一点 |
|---|---|---|
| agent loop | ✅ | #2 agent loop |
| model calls | ✅ | #2 agent loop |
| tool routing | ✅ | #3 tool registry |
| **handoffs** | ❌ **未覆盖** | — |
| **approvals** | ❌ **未覆盖** | — |
| tracing | ✅ | #6 tracing & evaluator |
| **recovery** | ❌ **未覆盖** | — |
| run state | ✅ | #5 state management |

**八项里覆盖了五项，漏掉的恰好是三项：handoffs、approvals、recovery。**

这个结果很说明问题。它不是"还可以再想想有没有别的"，而是**官方定义直接点名了三个缺口**。这三项也不是边角料——它们共同指向同一件事：**原框架描述的是一条 happy path**。

- 一个只会成功的 agent，不需要 recovery；
- 一个永远不必求助的 agent，不需要 approvals；
- 一个永远单打独斗的 agent，不需要 handoffs。

而真实 harness 里，**绝大部分代码量和绝大部分设计痛苦，恰恰都花在"不 happy 的那条路"上**。所以下面的优化版会把这三项补成一等公民（新 #6 / #7 / #8）。

---

## 二、逐点优化（原六点）

### #1 Task Spec —— 补强：把"成功标准"和"评测器"认成同一样东西

**原表述**：定义任务目标、输入、约束、成功标准和预算。

这一点其实**比两家官方定义都更前置、更清楚**。OpenAI/Anthropic 的定义大多从"loop"讲起，最接近的只有 OpenAI cookbook 那句 "the harness is the full contract around the model"。把 spec 单列出来是个好判断。

三处补强：

**(a) 成功标准要"机器可判定"，并且它和 #6 的 evaluator 是同一个东西。**

这是原框架里一个**被拆散了的统一体**。spec 里的"成功标准"和 evaluator 里的"判断任务是否完成"，写的是同一件事，只是**在不同时间被读取**：

- 在 run 之前读它 → 它是**契约**（告诉 agent 什么算做完）
- 在 run 之后读它 → 它是**评测器**（判定 agent 是否做完）

一旦意识到这点，一个设计原则就自动浮现了：**如果一条成功标准无法被写成评测器，它就不算成功标准，它只是愿望。**"代码质量要好"不是成功标准；"`pytest` 全绿且 `ruff check` 无错"才是。OpenAI 把这个叫做 **"done when"** ——harness 强制执行一套有纪律的"何时算完成"流程。

**(b) budget 是多维的，而且它不只属于 spec。**

预算至少有四个维度，且各自的失控方式不同：token / 墙钟时间 / 工具调用次数 / 金钱。更重要的是：**预算在 spec 里被声明，但必须在 loop 里被执行**（见 #7）。一个只写在 spec 里、运行时没人管的预算，等于没有预算。

**(c) spec 里要能声明"不确定性"。**

真实任务的 spec 往往是不完整的。好的 harness 允许 spec 显式留白，并规定留白该如何处理——是让模型自己假设，还是必须回来问人（这就接到了 #7 approvals）。这个"未知项该怎么办"的策略，本身就是 spec 的一部分。

---

### #2 Agent Loop —— 补强：harness 的活已经从"解析"变成"校验与路由"

**原表述**：模型根据上下文做决策，输出 action，harness 解析 action，执行工具，拿到 observation，再更新 state。

循环骨架是对的。两处需要更新：

**(a) "解析 action"这个说法，有点停留在 ReAct 时代。**

早年（ReAct / 手搓 prompt）确实需要用正则去文本里抠 `Action: search[...]`，解析是真活儿、也是主要的失败来源。但在原生 tool calling 之后，模型直接返回结构化的 tool_use 块，**解析基本不成为问题了**。

harness 在这一步的真正工作已经迁移为：

1. **校验**（validate）——参数符不符合 schema？值在不在合法域内？
2. **鉴权**（authorize）——这个调用，此刻，允许吗？（→ #4）
3. **路由**（route）——把它送到哪个执行后端？本地进程 / 沙箱 / 远程 MCP server？

用"解析"来命名这一步，会**低估**其中的鉴权环节——而鉴权恰恰是那道闸门的核心。建议改称 **route → validate → authorize → execute**。

> **后记（读完源码后的修正）**：我最初把这条流水线写成 `validate → authorize → route → execute`，顺口但**是错的**。两个项目的真实执行顺序都是 **route 在最前**——必须先根据工具名找到工具对象，才拿得到它的 schema，然后才谈得上校验参数。ClaudeCode 里还在 authorize 之前插了一道 **hook**（用户可配置的拦截钩子），完整顺序是 `route → validate → hook → authorize → execute`。这个小错误本身说明了一件事：**顺口的抽象很容易偏离真实控制流，必须拿源码校准。**

**(b) 每一轮迭代都是一次 context 的"重建"，不是"追加"。**

这是很容易滑过去的一点，但它决定了 #5 的设计。朴素实现把每轮的 observation 直接 append 到消息列表尾部，于是 context 单调增长直到爆掉。而成熟 harness 每一轮送进模型的，是一个**被重新组装出来的视图**：哪些历史被压缩了、哪些被丢弃了、哪些从外部存储重新拉回来了。

**loop 的每一次迭代，都是在回答"这一刻模型该看见什么"这个问题。** 想清楚这点，#5 就不再是"上下文管理"这个模糊说法，而是一个明确的职责：**每轮为模型构造视图。**

---

### #3 Tool Registry —— 补强：工具设计是"能力面"设计，且它在花你的 context 预算

**原表述**：每个工具有 schema、权限、超时和结构化返回，模型不能直接执行工具，必须经过 harness 的校验和路由。

后半句是承重墙（见开头）。前半句可以更进一步——原表述把工具当成**已知的、待登记的**东西，但真实工作里，**"设计哪些工具"本身才是主要难题**：

**(a) 工具集是一个"能力面（capability surface）"，需要被设计，而不只是被登记。**

同一组底层能力，可以暴露成 20 个细粒度工具，也可以暴露成 3 个粗粒度工具。这个选择直接决定 agent 的表现：

- 太细 → 模型要串很多步，每步都是一次出错机会，且 token 烧得快
- 太粗 → 单个工具语义过载，模型难以正确构造参数

一个经验判断：**如果你发现模型总是按固定顺序连续调用 A→B→C，那 A、B、C 应该被合并成一个工具。** 这个固定序列是模型在替 harness 做本该由 harness 做的编排。

**(b) 工具的 schema 和 description 是要占 context 的——它们是有成本的。**

每个工具的定义都常驻在模型的每一次调用里。挂 60 个 MCP 工具，意味着每一轮都要为这 60 份描述付费，而且模型的选择空间被稀释、选错率上升。**工具不是越多越好，工具是一种负债。** 这也是为什么按需加载工具（tool search / 延迟加载 schema）会成为一个真实的架构选项。

**(c) "结构化返回"要补一句：返回体的裁剪，和错误信息的措辞，都是 prompt engineering。**

工具返回的不是"数据"，是**下一轮的输入 context**。一个返回 50KB JSON 的工具，正在往模型脑子里灌垃圾。harness 必须负责裁剪、摘要、分页。

同理——**错误信息是写给模型看的，不是写给 log 看的。** `Error: ENOENT` 对模型近乎无用；`File not found: /a/b.py. Did you mean /a/b_test.py? Use Glob to list the directory.` 能让模型自己恢复。这一条直接通向新增的 #6。

---

### #4 Sandbox & Policy —— 补强：把"声明"和"执行"分开，并引入三态

**原表述**：限制文件系统、shell、网络、数据库等资源，防止 agent 越权或污染真实环境。

对，但 sandbox 和 policy 被混在一起了，它们是两种不同的东西：

| | **Policy（策略）** | **Sandbox（沙箱）** |
|---|---|---|
| 是什么 | **声明式**的规则：什么允许、什么禁止 | **执行环境**：即使规则被绕过，物理上也做不到 |
| 在哪生效 | 闸门处，调用**之前**判定 | 进程/容器/网络层，调用**期间**约束 |
| 失效后果 | 该拒的没拒 | 爆炸半径不受控 |
| 类比 | 门禁名单 | 防爆墙 |

**两者是纵深防御的两层，不能互相替代。** policy 说"不许 `rm -rf /`"，sandbox 保证"就算真跑了，炸的也只是一个临时容器"。只有 policy 没有 sandbox，是在赌自己的规则没有漏洞——而规则总有漏洞。

**另外：权限不是二值的，是三态的。**

原表述隐含 allow/deny 两态。真实 harness 普遍是**三态**：

- **allow** —— 自动放行（读文件、跑测试）
- **ask** —— 暂停，问人（改生产配置、发网络请求、`git push`）
- **deny** —— 直接拒绝，并把拒绝理由作为 observation 喂回模型

中间那个 **ask** 极其关键，它正是 OpenAI 官方定义里的 **approvals**，也是被原框架漏掉的一项——它会在下面 #7 展开。而 **deny 时把理由喂回模型**，则是让 agent 能自我纠正而不是空转的关键（同样通向 #6）。

---

### #5 State & Context Management —— 补强：区分"工作内存"与"持久状态"

**原表述**：不只是把历史塞进 prompt，而是维护结构化状态、关键 observation、当前 plan、已完成步骤和上下文压缩。

**这一点的洞察力是六点里最高的**——"不只是把历史塞进 prompt"这个判断，正是新手和成熟实现的分水岭。

补强的方式是把它**劈成两半**，因为这里藏着两个物理性质完全不同的东西：

| | **Working Context（工作内存）** | **Durable State（持久状态）** |
|---|---|---|
| 存在哪 | 模型的 context window 里 | context window **外**（文件、git、DB、事件日志） |
| 容量 | 有限、昂贵、会满 | 近乎无限、廉价 |
| 生命周期 | **活不过一次 context 重置** | 跨 context、跨会话、跨进程崩溃 |
| 类比 | RAM | 磁盘 |

**关键推论：任何只存在于 working context 里的东西，都是随时会丢的。**

Anthropic 那篇 [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) 整篇讲的就是这件事——他们的做法是让 agent 把进度写进 `claude-progress.txt`、把成果 commit 进 git。**这样即使 context 被完全清空，下一个 agent 读文件和 git log 就能接着干。**

于是"上下文压缩"这个动作的本质变了：它不是"把历史压小一点"，而是——

> **压缩 = 决定什么东西**外化（externalize）**到持久层，什么东西**丢弃**，剩下的才留在 working context 里。**

压缩之所以敢丢，是**因为**重要的东西已经落盘了。**没有持久层的压缩，就是纯粹的失忆。** 这是原表述里"结构化状态"和"上下文压缩"两个词之间缺失的那根因果链条。

---

### #6【新增】Error, Recovery & Progress —— 对应官方的 **recovery**

> 这是官方定义点名、而原框架未覆盖的第一项。

原来的 loop 是一条 happy path：决策 → 执行 → observation → 更新。但真实 harness 里，**最难的部分是"出错之后会怎样"**。至少要处理四类失败，而它们的应对方式完全不同：

| 失败类型 | 例子 | harness 该做什么 |
|---|---|---|
| **工具执行失败** | 命令返回非零、超时、网络 5xx | **重试**（带退避），或把错误**作为 observation 喂回**让模型换招 |
| **模型输出非法** | 参数不合 schema、幻觉出不存在的工具 | 在闸门处拦下，**把校验错误喂回**模型（不要静默丢弃） |
| **语义失败** | 命令成功了，但结果是错的 | 靠 #9 的 checker 发现；harness 本身看不出来 |
| **卡死 / 空转** | 反复调同一个工具、来回改同一个文件、无进展 | **卡死检测** + 强制打断 |

三个要点：

**(a) 失败时模型看见的那段文字，是 harness 最重要的 prompt 之一。**

前面提过，这里正式确立：**observation 是 harness 写给模型的信**。一次失败的工具调用，是 harness 唯一能"教"模型的时刻。写 `Error: ENOENT` 是在浪费这个时刻。

**(b) 必须有前进保证（forward progress guarantee）。**

agent 最典型的失败模式不是"崩了"，而是**"活着，但在原地打转"**——反复尝试同一个失败的操作，把预算烧光。harness 需要主动检测：

- 连续 N 次工具调用没有改变任何持久状态？
- 同一个 tool call（同参数）重复出现？
- 编辑在两个版本之间来回震荡？

检测到之后，要**打断并升级**——换策略、清 context 重来、或交给人（→ #7）。**没有卡死检测的 agent，本质上是一个会烧钱的死循环。**

**(c) 崩溃恢复。**

进程挂了怎么办？这正是持久状态（#5）真正兑现价值的地方——Anthropic 的 Managed Agents 就是靠**从 session 事件日志重放**来恢复。能不能从崩溃中接着跑，直接检验你的 #5 做得是否扎实。

---

### #7【新增】Termination & Human Handoff —— 对应官方的 **approvals**

> 官方点名、原框架未覆盖的第二项。

原来的 loop **没有出口**。它只描述了怎么转，没描述**怎么停**。而"何时停止"是 harness 最关键的控制决策之一。

**(a) 一个 loop 至少有四个出口，缺一不可：**

1. **成功** —— evaluator 判定 done-when 满足（→ #1 / #9）
2. **预算耗尽** —— token / 时间 / 调用数 / 金钱触顶（这就是 #1 的预算被**真正执行**的地方）
3. **模型主动交还** —— agent 认为自己做完了，或认为自己做不了
4. **升级给人** —— 需要审批，或需要澄清

**注意出口 2**：预算在 #1 里只是被"声明"。它必须在 loop 的每一轮被**检查和递减**，否则就是一纸空文。这是原框架里 #1 和 #2 之间断掉的一根线。

**(b) Human-in-the-loop 是一等公民，不是异常处理。**

这是原框架完全没有的一层，而两家官方都把它当核心能力：

- OpenAI 的定义里直接列了 **approvals**
- Anthropic 有 permission modes、`AskUserQuestion` 工具

人的介入有两种，性质不同：

| | **Approval（审批）** | **Clarification（澄清）** |
|---|---|---|
| 谁发起 | **harness** 发起（policy 命中 `ask`） | **模型**发起（spec 有留白，见 #1c） |
| 在问什么 | "我要做 X，准吗？" | "spec 没说清楚，你想要哪种？" |
| 触发点 | 闸门处，动作**执行前** | 任意时刻，模型意识到信息不足时 |

把人的介入当成一等公民，harness 就必须支持**暂停 → 持久化 → 等待 → 恢复**——而这又回到了 #5 的持久状态。**这几块是互相咬合的，不是并列的清单项。**

---

### #8【新增】Orchestration —— 对应官方的 **handoffs**

> 官方点名、原框架未覆盖的第三项。

原框架默认是**单 agent 单 context**。但 harness 的职权不止"下一个跑哪个**工具**"，还包括"下一个跑哪个 **agent / 哪个 context**"。

**(a) 子 agent 的本质是"context 隔离"，不是"角色扮演"。**

这是最容易被误解的一点。派子 agent 的主要收益**不是**"让一个扮演测试专家的角色去写测试"（那基本是幻觉收益），而是：

> **子 agent 有自己独立的 context window。** 它可以读 50 个文件、烧 20 万 token 去搜索，最后只把一段 200 字的结论交回主 agent。**那 20 万 token 的垃圾，永远不会污染主 agent 的 context。**

所以子 agent 是一种**上下文预算管理手段**——它和 #5 是同一个问题的两种解法。（对应 Anthropic 的 subagent、OpenAI 的 handoff。）

**(b) 编排的控制流该由谁决定？**

- **模型决定**（模型自己选择派谁）→ 灵活，但不可预测、难复现
- **代码决定**（harness 用确定性代码写死 fan-out / pipeline / 条件分支）→ 可复现、可测试，但僵硬

成熟做法通常是**混合**：用代码固定住宏观骨架（先调研 → 再实现 → 最后评审），在每个阶段内部让模型自由发挥。Anthropic 的 [A harness for every task](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code) 讲的正是这件事。

---

### #9 Tracing & Evaluation —— 补强：区分"评这一次 run"和"评这个 harness"

**原表述**：记录每一步 tool call、日志、token、latency、错误和最终结果，并通过测试、metric、rule-based checker 或 LLM judge 判断任务是否完成。

组件列举是完整的。但这里有一个**层级混淆**——原表述把 evaluator 的用途完全落在"判断这次任务是否完成"上，这只是**其中一半，而且是不太重要的那一半**：

| | **Run-level（单次运行）** | **Harness-level（跨运行）** |
|---|---|---|
| 在问什么 | "**这一次**做完了吗？" | "**这个 harness** 该怎么改？" |
| 消费者 | agent 自己 / 调用方 | **写 harness 的人（或 agent）** |
| 时间尺度 | 秒 ~ 分钟 | 天 ~ 周 |
| 输出 | done / not done | 改哪个 prompt、加哪个工具、**删哪个模块** |

**原框架只覆盖了左列。而右列才是 trace 真正的价值所在**，两家官方在这点上高度一致：

- **OpenAI 的飞轮**：真实 traces → 人和模型的反馈 → 沉淀成 evals → 以此为证据**提出下一轮 harness 改动**，交给 Codex 实现。
- **Anthropic 的减法**：harness 编码了"模型现在做不到什么"的**假设**；模型一变强，这些假设就**过期**、变成 **dead weight**。所以要定期问：**"哪些现在可以拿掉了？"**

所以 #9 的完整形态是：

> **trace 不只是 debug 工具，它是 harness 演化的原料。** 一个没有人（或没有 agent）定期去读 trace 并据此修改 harness 的系统，会随着模型升级而**持续劣化**——因为它的假设在老化，而没有人去清理。

**这是整个体系里唯一一个"元"组件**：其它八个是在跑 agent，只有它是在**改 harness 自己**。

---

## 三、重组：三个时间尺度

九个组件平铺成一个 checklist 是低效的。它们其实**按"何时被决定"自然分成三层**——这个结构也正好对应 OpenAI 的 "control plane" 与 "full contract around the model" 两种说法：

```
┌─────────────────────────────────────────────────────────────┐
│  契约层 · Contract          run 开始之前就已经确定           │
│  ─────────────────────────────────────────────────────────  │
│  #1 Task Spec        目标、输入、约束、done-when、budget     │
│  #3 Tool Registry    能力面：schema / 粒度 / 返回裁剪        │
│  #4 Policy & Sandbox 声明式规则 + 物理隔离（allow/ask/deny） │
│                                                             │
│  → 这一层是"静态"的，是 agent 跑起来之前签好的合同           │
│  → OpenAI: "the full contract around the model"             │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  运行时层 · Runtime            run 进行之中                  │
│  ─────────────────────────────────────────────────────────  │
│  #2 Agent Loop         validate → authorize → route → exec   │
│  #5 State & Context    working context / durable state       │
│  #6 Error & Recovery   重试、observation 即 prompt、卡死检测 │
│  #7 Termination        四个出口 + human-in-the-loop          │
│  #8 Orchestration      子 agent = context 隔离               │
│                                                             │
│  → 这一层是"动态"的，是那道闸门每一轮的实际工作             │
│  → OpenAI: "the control plane around the model"             │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  反馈层 · Feedback              run 结束之后                 │
│  ─────────────────────────────────────────────────────────  │
│  #9 Tracing & Eval    run-level：这次成了吗                  │
│                       harness-level：harness 该怎么改        │
│                                                             │
│  → 这一层是"元"的，它的产出是对上面两层的修改                │
│  → 它把箭头绕回契约层，形成闭环                              │
└─────────────────────────────────────────────────────────────┘
                            │
                            └──────► 回到契约层，修改 spec / 工具 / policy
```

**这个闭环是重点。** 没有第三层，前两层会静态腐化——它们编码的关于"模型做不到什么"的假设，会随着模型变强而逐条过期，但**没有任何机制去发现和清除它们**。

---

## 四、一处措辞需要收紧："可复现"

原文的目标里写了 **"可复现"**。这个词在 LLM agent 语境下需要打个折扣，否则会给自己设一个达不到的目标：

- 模型采样本身是**非确定性**的（即使 temperature=0，也仍有硬件/批处理层面的浮点不确定性）；
- 工具作用于一个**不断变化的外部世界**（时间、网络、文件系统、别人的 commit）。

所以严格意义上的"同样输入 → 逐比特同样输出"**做不到，也不该作为目标**。实际能拿到、也真正有用的是三个更弱但更诚实的性质：

| 性质 | 含义 | 靠什么实现 |
|---|---|---|
| **可回放（replayable）** | 事后能完整重看这一次到底发生了什么 | #9 trace |
| **可重演（re-runnable）** | 能拿录好的 observation 重跑某一段，不碰真实世界 | #9 trace + #3 工具可 mock |
| **可归因（attributable）** | 出了问题，能定位到是哪一步、哪个工具、哪段 context 导致的 | #9 + #5 |

**把"可复现"换成"可回放 / 可重演 / 可归因"**，目标就从一个做不到的承诺，变成了三个可以验收的工程指标。

于是原文那句总结可以更新为：

> harness 是 agent 的**契约层、运行时、权限层、观测层、评测层**，
> 目标是让 agent 的行为**可控、可回放、可归因、可评估**——
> **并且让 harness 自己可以被持续修改。**

（最后半句是新加的，它对应 #9 的 harness-level，也是两家官方都反复强调、而原框架完全没有的一个维度。）

---

## 五、最后一条，也是最容易被这份文档误导的一条

> ### 这九个组件是一份**菜单**，不是一份**清单**。

一份列了九个组件的文档，读起来天然像是在说"你必须把这九个都建出来"。**恰恰相反。**

**每增加一层控制，都在花两样东西**：
1. 模型的 **context 预算**（每个工具描述、每条规则都常驻在每一次调用里）
2. 模型的 **自主性**（你替它做的每个决定，都是它不能再做的决定）

而 Anthropic 最核心的那个告诫，正是冲着这个来的：

> **harness 编码的是"模型现在做不到什么"的假设。模型变强，假设就过期，脚手架就变成 dead weight。**
>
> 以及：**"Find the simplest solution possible, and only increase complexity when needed."**

所以正确的用法是**倒过来的**：

- **不是**"照着九点建一个完整 harness"；
- **而是**"从最小的 harness（loop + 几个工具）开始，**每加一个组件，都要能说出它在防哪一个真实发生过的失败**"。

一个跑得好的 agent，它的 harness 里**不应该有任何一个组件是'以防万一'加上去的**——每一个都应该有一次具体的事故作为它存在的理由。而当模型升级、那次事故不再可能发生时，**这个组件就该被删掉。**

> **建 harness 是加法，维护 harness 是减法。** 大部分人只做了前一半，于是他们的 harness 随着模型变强而越来越重、越来越拖后腿。

---

## 附：优化前后对照

| | 原六点 | 优化后 |
|---|---|---|
| — | （隐含在 #3 里的一句话） | **核心不变量**：模型只产生意图，从不产生效果 |
| #1 | task spec | Task Spec：done-when 必须机器可判定；**spec 与 evaluator 同源**；budget 多维 |
| #2 | agent loop（解析 action） | Agent Loop：**route → validate → hook → authorize → execute**（源码校准后的真实顺序）；每轮是 context **重建**而非追加 |
| #3 | tool registry | Tool Registry：工具集是**能力面设计**；**工具是负债**（占 context）；返回体与错误信息都是 prompt |
| #4 | sandbox + policy | **拆开**：policy（声明，闸门处判定）vs sandbox（物理，爆炸半径）；权限是 **allow/ask/deny 三态** |
| #5 | state/context | **劈成两半**：working context（RAM）vs durable state（磁盘）；压缩 = **外化 + 丢弃**，没有持久层的压缩就是失忆 |
| — | ❌ 无 | **#6 Error & Recovery**（官方 *recovery*）：observation 即 prompt；**前进保证 / 卡死检测** |
| — | ❌ 无 | **#7 Termination & Human Handoff**（官方 *approvals*）：loop 的**四个出口**；approval vs clarification |
| — | ❌ 无 | **#8 Orchestration**（官方 *handoffs*）：子 agent 的本质是 **context 隔离**，不是角色扮演 |
| #6 | tracing + evaluator | Tracing & Eval：区分 **run-level**（这次成了吗）与 **harness-level**（harness 该怎么改）；trace 是**演化的原料** |
| 总结 | 运行时 / 权限 / 观测 / 评测 | + **契约层**；"可复现" → **可回放 / 可重演 / 可归因**；+ **harness 自身可持续修改** |
| 用法 | （未提及） | 九点是**菜单不是清单**；建 harness 是加法，**维护 harness 是减法** |

---

## 参考

- 官方定义整理：[01-harness-official-definitions.md](./01-harness-official-definitions.md)
- OpenAI · [The next evolution of the Agents SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/) —— "control plane" 八项职责，本文第一节的对账基准
- OpenAI · [Harness engineering](https://openai.com/index/harness-engineering/) —— harness engineering 作为新工种
- OpenAI · [Build an Agent Improvement Loop](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop) —— "full contract around the model"；trace→eval→harness 飞轮
- Anthropic · [Agent Harness Design: 3 Patterns](https://claude.com/blog/harnessing-claudes-intelligence) —— harness 编码会过期的假设；做减法
- Anthropic · [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) —— 持久状态跨 context window
- Anthropic · [Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) —— "最简方案优先"
