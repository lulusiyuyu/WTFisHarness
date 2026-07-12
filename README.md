# WTFisHarness

> Agent harness 到底是什么？把它拆成九个组件，然后钻进 ClaudeCode 和 Codex 的源码里，逐个看它们怎么实现。

**📖 在线阅读：<https://lulusiyuyu.github.io/WTFisHarness/>**

OpenAI 叫它**控制平面**，Anthropic 叫它**脚手架**。说的是同一件事：**模型之外的那一整套东西**——循环、工具、上下文管理、编排与护栏。

这个仓库做两件事：

1. **建立框架** —— 从两家官方定义出发，整理出一个九组件的心智模型（`docs/`）
2. **验证框架** —— 把这九个组件拿到两个真实的 coding agent 源码里逐一对照（`site/`）

---

## 承重墙

整个体系只靠一条不变量撑着：

> **模型只产生意图，从不产生效果。**
>
> 模型输出的永远只是一个"我想调用 X"的提议。这个提议和真实世界之间，永远隔着 harness 这道闸门。

权限、沙箱、追踪、回放——四层能力全都是这一条的推论。**任何绕过闸门的路径，会同时击穿这四层。**

---

## 内容

### 概念（`docs/`）

| | |
|---|---|
| [01 · 官方定义](docs/01-harness-official-definitions.md) | OpenAI 与 Anthropic 各自怎么定义 harness（只收官方来源） |
| [02 · 心智模型](docs/02-harness-mental-model.md) | 九组件框架：三个时间尺度、一条不变量 |

### 源码拆解（`site/`）

打开 `site/index.html`。**不需要 agent 开发经验，也不需要懂 TypeScript / Rust**——术语第一次出现都会解释，代码都会讲清在干什么。

**前置知识**（`site/foundations/`，先读这个打地基）：什么是 agent 与 harness · LLM 怎么被调用 · TS/Rust 语法速览 · 两个项目的架构地图。

**九大组件**，按"何时被决定"分三层：

- **契约层**（跑起来之前）—— Task Spec · Tool Registry · Policy & Sandbox
- **运行时层**（跑的过程中）—— Agent Loop · State & Context · Error & Recovery · Termination & Human · Orchestration
- **反馈层**（跑完之后）—— Tracing & Eval

**专项深挖**，每个横跨两个项目对照：

- **实现细节**（Q1–Q8）：上下文如何组装 · 工具以何种形式告诉 LLM · 超长输出怎么截 · 压缩 prompt 原文 · 循环如何判断结束 · 最小 loop · 过程管控 · 沙箱怎么跑起来
- **上下文与缓存深水区**（Q9–Q13）：多轮会话怎么攒起来 · 流式 tool call 的解析与调度 · 上下文五级回收体系 · prompt 缓存工程 · Tool / MCP / Skill 的区别

---

## 研究对象

| 项目 | 语言 | 规模 | 核心链路 |
|---|---|---|---|
| [Rito-w/ClaudeCode](https://github.com/Rito-w/ClaudeCode) | TypeScript | ~2000 文件 / 51 万行 | `src/query.ts` → `queryLoop` |
| [openai/codex](https://github.com/openai/codex) | Rust | ~100 crate | `codex-rs/core` |

源码不入库。要自己跑一遍分析：

```bash
git clone --depth 1 https://github.com/Rito-w/ClaudeCode.git claudecode-src
git clone --depth 1 https://github.com/openai/codex.git codex-src
```

（两者都已在 `.gitignore` 里。）

---

## 一句话总结

**建 harness 是加法，维护 harness 是减法。**

harness 编码的是"模型现在做不到什么"的假设。模型一变强，假设就过期，脚手架就变成 dead weight。大部分人只做了加法那一半。

---

*源码分析仅供学习研究。*
