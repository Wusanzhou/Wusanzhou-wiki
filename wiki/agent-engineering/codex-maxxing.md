# Codex-Maxxing

> Sources: OpenAI, 2026-06-22
> Raw: [Codex-maxxing for long-running work](../../raw/2026-06-30-openai-news/2026-06-22-codex-maxxing-long-running-work.md); [OpenAI News RSS](../../raw/2026-06-30-openai-news/2026-06-30-openai-news-rss.xml)

## 概览

2026 年 6 月 22 日，OpenAI 发布了一篇关于 **Jason Liu** 的报道。他是一名 AI 工程师，开发了 "Codex-maxxing"——一套使用 Codex 保存上下文、管理复杂项目并跨 session 保持连贯工作的方法，超越了单次 prompt 的能力上限。

## 核心技术

**上下文保存** — Liu 将工作组织为显式的保存/恢复点 session，使用检查点文件捕获代码库的状态和推理链。这使得 Codex 能够在不丢失先前推导的情况下恢复复杂任务。

**项目脚手架** — 不把每次 prompt 当作孤立的请求，Liu 设计的 prompt 结构携带项目级上下文——架构决策、编码规范和依赖关系图——使每次交互都基于完整的项目现实。

**迭代精炼** — 长久运行的工作被拆分为可验证的单元：Codex 产出结果，Liu 审阅，循环以逐渐精细的粒度重复。这与 Building Effective Agents 中的"从简单开始，逐步升级"模式一致。

## 意义

Codex-maxxing 代表了从将 AI 当作一次性查询工具到将其视为持久协作伙伴的转变。这些技术预示了 Ona 收购（为 Codex Agent 提供持久化云环境）的架构方向，并指向将定义 Agent 化软件开发的未来工作流模式。

## 与 GStack 的关系

Liu 的技术与 GStack 技能套件的"煮沸海洋"完整性原则在哲学上是一致的——两者都假设 AI 使边际成本趋近于零，因此瓶颈变成了人在长时间工作流中维持上下文和方向的能力。

## 参见

- [GStack](gstack.md) — 具有互补上下文管理模式的多角色 Agent 工作流套件
- [OpenAI Agent 研究](openai-agents-research.md) — 展示长时 Agent 生产力的研究论文
- [OpenAI 收购 Ona](openai-acquires-ona.md) — 持久化 Codex 环境的基础设施
- [Building Effective Agents](building-effective-agents.md) — "从简单开始"的架构原则
