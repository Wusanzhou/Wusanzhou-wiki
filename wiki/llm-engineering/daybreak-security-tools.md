# Daybreak 安全工具

> Sources: OpenAI, 2026-06-22
> Raw: [Daybreak: Securing the World](../../raw/2026-06-30-openai-news/2026-06-22-daybreak-securing-the-world.md); [OpenAI News RSS](../../raw/2026-06-30-openai-news/2026-06-30-openai-news-rss.xml)

## 概览

2026 年 6 月 22 日，OpenAI 发布了 **Daybreak**，一套旨在帮助组织大规模发现、验证和修复漏洞的安全工具套件。该计划包括两款旗舰产品：**Codex Security** 和 **GPT-5.5-Cyber**。

## 核心产品

**Codex Security** — 一款 Agent 化安全工具，利用 Codex 的自主编程能力在源代码、依赖项和基础设施配置中识别、分类和修复漏洞。它在 CI/CD 流水线中运行，提供持续的安全覆盖。

**GPT-5.5-Cyber** — 专门为网络安全任务微调的模型变体，包括漏洞研究、利用分析和安全公告解读。它通过处理分析层——确定哪些漏洞可利用、在什么上下文中以及严重程度——来补充 Codex Security。

## Patch the Planet

与 Daybreak 同时，OpenAI 推出了 **Patch the Planet**，这是一项支持开源维护者的计划，使用 Codex Security 和 GPT-5.5-Cyber 来发现、验证和修复关键开源软件包中的漏洞。发现结果由人类安全专家审查后方可提交补丁，将 AI 的规模能力与人类判断力相结合。

## 意义

Daybreak 代表了 OpenAI 进入 AI 原生安全市场，将 Codex 定位为不仅是一个开发工具，还是一个安全运营平台。该计划与 GPT-5.6 Sol 的网络安全重点形成互补，并为大规模自主漏洞管理奠定了基础。

## 参见

- [GPT-5.6 Sol](../llm-research/gpt-5-6-sol.md) — Sol 的网络安全能力与 Daybreak 互补
- [GStack](../agent-engineering/gstack.md) — 适用于安全工作流的 Agent 编排模式
- [Building Effective Agents](../agent-engineering/building-effective-agents.md) — 可靠安全 Agent 的架构原则
