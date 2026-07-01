# Applied LLMs — 构建 LLM 产品的实战手册

> Sources: Eugene Yan, Bryan Bischof, Charles Frye, Hamel Husain, Jason Liu, Shreya Shankar, 2024-06; applied-llms.org
> Raw: [课程主页](../../raw/2026-06-24-applied-llms/Applied LLMs.md); [0001-prompting-rag](../../raw/2026-06-24-applied-llms/learning-records/0001-prompting-rag.md)

## Overview

六位从业者一年实战经验的系统总结，覆盖从 prompt 调试、RAG 优化、评估体系到团队搭建和长期战略的完整链路。定位为连接理论（GPT-3/RAG/InstructGPT）、决策（Building Effective Agents）和实现（12-Factor Agents）的工程实战手册。

## Tactical：日常实战技巧

### Prompt 工程

- **n-shot 四则规则**：n≥5；示例匹配生产分布；不一定要配对（问题和答案可以不成对展示）；包含工具调用示例
- **Chain-of-Thought**：把思考步骤写具体，不只是"想想步骤"，能显著降低幻觉
- **结构化输入输出**：Claude 偏爱 XML，GPT 偏爱 Markdown/JSON；用 Instructor/Outlines 做结构化约束
- **God Prompt 反模式**：一个小 prompt 做好一件事，可独立拆分、调试、评估
- **上下文裁切**：打印出来读一遍，凿掉多余信息

### RAG 质量三要素

| 维度 | 含义 | 衡量标准 |
|------|------|---------|
| **相关性** | 检索到的文档和问题有多相关 | MRR / NDCG |
| **信息密度** | 每段文本的信息浓度 | 精炼不碎片化 |
| **详细度** | 信息完整不遗漏 | 覆盖答案所需全量信息 |

BM25 关键词搜索仍是有效基线，混合搜索（稀疏 + 稠密）最稳妥。长上下文模型不会取代 RAG —— 成本线性增长，检索 + 排序永远有价值。

## 关键原则

- **Prompt 是可学的技能，不是玄学** —— 有系统方法，可以练习和改进
- **评估体系是贯穿全文的核心** —— 没有评估就没有迭代方向
- **从 demo 到生产还需要**：监控、错误处理、成本控制、用户反馈闭环
- **简单优先同样适用于 prompt** —— 小 prompt 做好一件事

## See Also

- [Building Effective Agents](../agent-engineering/building-effective-agents.md) — 决策框架：该用什么模式
- [12-Factor Agents](../agent-engineering/twelve-factor-agents.md) — 实现指南：代码怎么写
- [RAG 论文](../llm-research/rag-paper.md) — RAG 的理论基础
- [GPT-3 论文](../llm-research/gpt3-paper.md) — 理解 LLM 能力来源
- [InstructGPT 论文](../llm-research/instructgpt-paper.md) — 理解对齐训练
 - [GStack](../agent-engineering/gstack.md) — 本文工程原则在工具链中的落地实现
 - [BBVA Enterprise AI](bbva-enterprise-ai-banking.md) — 企业级 LLM 部署案例：100,000 人银行
 - [Daybreak Security Tools](daybreak-security-tools.md) — LLM 在安全领域的工程化应用
 - [Jalapeño Inference Chip](jalapeno-inference-chip.md) — 推理硬件影响 LLM 工程成本结构
