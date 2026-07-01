# LifeSciBench（生命科学基准测试）

> Sources: OpenAI, 2026-06-17
> Raw: [Introducing LifeSciBench](../../raw/2026-06-30-openai-news/2026-06-17-introducing-life-sci-bench.md); [OpenAI News RSS](../../raw/2026-06-30-openai-news/2026-06-30-openai-news-rss.xml)

## 概览

2026 年 6 月 17 日，OpenAI 推出了 **LifeSciBench**，一个由专家编写和评审的基准测试，用于评估 AI 系统处理真实生命科学研究任务和决策的能力。与测试狭窄事实回忆的传统基准不同，LifeSciBench 评估多步推理、实验设计和科学判断。

## 设计

LifeSciBench 通过与领域专家合作创建，他们编写了反映真实研究工作流的任务：
- **实验设计** — 评估 AI 是否能提出有效的实验方案
- **数据解释** — 评估从复杂生物数据中得出正确结论的能力
- **文献综合** — 测试跨相关研究提取和应用发现的能力
- **安全评估** — 评估拟议研究中的生物安全风险意识

每个任务都包含专家审核的正确答案和评分标准，旨在区分真正理解和听起来合理但错误的回答。

## 意义

LifeSciBench 填补了 AI 评估中的一个空白：大多数基准测试要么测试通用知识（MMLU、GPQA），要么测试狭窄的编程任务（HumanEval、SWE-bench），但没有一个基准能充分捕捉 AI 系统在生命科学研究中越来越被要求的开放式、多步科学推理。

## 参见

- [AI 化学家](ai-chemist-medicinal-chemistry.md) — AI 在生命科学中的实际应用
- [GPT-5.6 Sol](gpt-5-6-sol.md) — 新一代模型在科学基准上的表现
- [Deployment Simulation](deployment-simulation.md) — 互补的安全评估方法
- [RAG Paper](rag-paper.md) — 支持文献综合任务的检索技术
