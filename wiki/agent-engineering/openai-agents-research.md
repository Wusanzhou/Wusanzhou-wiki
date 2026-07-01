# OpenAI Agent 研究报告

> Sources: OpenAI, 2026-06-25
> Raw: [How agents are transforming work](../../raw/2026-06-30-openai-news/2026-06-25-how-agents-are-transforming-work.md); [OpenAI News RSS](../../raw/2026-06-30-openai-news/2026-06-30-openai-news-rss.xml)

## 概览

2026 年 6 月 25 日，OpenAI 发表了一篇关于 AI Agent 如何改变工作的研究论文。该研究提供了实证证据，表明 Agent——能够执行更长、多步骤任务且只需最少人工干预的 AI 系统——正在跨知识工作角色扩展生产力。

## 主要发现

**任务复杂度扩展** — 论文证明，现代 AI Agent（基于 GPT-5 系列）能比早期系统在更长时间跨度上保持连贯的任务执行，实现了以小时或天为单位的工作流，而非分钟。

**跨角色生产力** — 在软件工程、数据分析、运营和研究角色中都观察到了生产力提升。但提升并不均匀：具备明确定义、可组合子任务的角色受益最大。

**人在回路设计** — 最有效的部署使用了结构化交接模式：Agent 处理明确定义的子任务，将模糊决策升级给人类审核者。这与 Building Effective Agents 中描述的升级模式一致。

## 与既有工作的关系

这篇论文填补了 OpenAI 产品级 Agent 能力（如 Codex 的长久运行模式和 Ona 收购中的持久化云环境）与 12-Factor Agents 框架中编码的工程原则之间的鸿沟。它为这些原则为何重要提供了经验基础。

## 参见

- [Building Effective Agents](building-effective-agents.md) — Anthropic 的 Agent 架构指南
- [12-Factor Agents](twelve-factor-agents.md) — 生产级 Agent 的工程原则
- [GStack](gstack.md) — 多 Agent 编排框架
- [Codex-maxxing](codex-maxxing.md) — 长久运行 Codex 的实战模式
- [OpenAI 收购 Ona](openai-acquires-ona.md) — 持久化 Agent 环境的基础设施
