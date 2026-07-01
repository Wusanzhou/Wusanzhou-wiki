# OpenAI 收购 Ona

> Sources: OpenAI, 2026-06-11
> Raw: [OpenAI to acquire Ona](../../raw/2026-06-30-openai-news/2026-06-11-openai-to-acquire-ona.md); [OpenAI News RSS](../../raw/2026-06-30-openai-news/2026-06-30-openai-news-rss.xml)

## 概览

2026 年 6 月 11 日，OpenAI 宣布计划收购 **Ona**，一家提供安全、持久化云开发环境的公司。此次收购旨在将 Codex 从单次 session 的编程助手扩展为在企业工作流中运行长久、持久化 AI Agent 的平台。

## 战略意义

**持久化环境** — Ona 的技术使 Codex Agent 能够跨 session 维护状态、访问安全的企业资源，并在单次交互结束后继续运行后台任务。这解决了 Building Effective Agents 框架中识别的关键限制：每次重置就丢失上下文的 Agent 受到严重约束。

**企业级安全** — Ona 的环境提供沙箱化、可审计的执行上下文，具有适当的访问控制，使 Codex 在受监管行业（金融、医疗、政府）中可行——这些行业短暂的 prompt-响应周期不满足合规要求。

**长久运行 Agent** — 这次收购直接实现了 Codex-maxxing 实践中描述的愿景：Agent 可以在数小时或数天的任务中工作，维护决策上下文，并在 session 之间干净地交接。

## 市场背景

该公告与其他 2026 年 6 月的企业里程碑同时出现——三星电子的全球部署、BBVA 的 100,000 员工推广、戴尔的混合/本地 Codex 合作——表明 OpenAI 在协调推动使持久化 Agent 成为标准的企业 AI 界面。

## 参见

- [Codex-maxxing](codex-maxxing.md) — 长久运行 Codex session 的实战模式
- [OpenAI Agent 研究](openai-agents-research.md) — 展示 Agent 规模化生产力的研究
- [Building Effective Agents](building-effective-agents.md) — 可靠 Agent 的架构原则
- [GStack](gstack.md) — 将从持久化环境中受益的多 Agent 编排
