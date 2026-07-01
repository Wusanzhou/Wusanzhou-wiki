# RAG — Retrieval-Augmented Generation

> Sources: Lewis et al. (Facebook AI Research), 2020; arXiv:2005.11401
> Raw: [课程主页](../../raw/2026-06-24-rag-paper/RAG 论文.md); [0001-rag-overview](../../raw/2026-06-24-rag-paper/learning-records/0001-rag-overview.md); [0002-retriever](../../raw/2026-06-24-rag-paper/learning-records/0002-retriever.md); [0003-two-generation-modes](../../raw/2026-06-24-rag-paper/learning-records/0003-two-generation-modes.md); [0004-applications-limitations](../../raw/2026-06-24-rag-paper/learning-records/0004-applications-limitations.md)

## Overview

RAG（检索增强生成）解决了 LLM 的根本痛点：**知识是静态的，训练后就冻结了**。它为 LLM 接上外部知识库，让模型现场"翻书"而不是纯靠记忆回答。

RAG = 检索器（Retriever）+ 生成器（Generator），两个组件端到端联合训练。

## 核心概念

### 两种记忆

| 类型 | 类比 | 特点 |
|------|------|------|
| **参数记忆（Parametric）** | 脑子里的知识 | 训练时写入，静态，无法更新 |
| **非参数记忆（Non-Parametric）** | 可以随时翻的书 | 外部知识库，可更新，可追溯 |

RAG 让两种记忆协同工作：脑子推理 + 翻书查证。即使正确答案不在检索文档中，模型仍能答对 —— 两套记忆互补。

### 检索器（Retriever）

- **DPR 双编码器**：问题编码器 + 文档编码器，各自产出 768 维向量，点积算相似度
- **稠密检索**（语义匹配）vs **稀疏检索**（BM25 关键词匹配），DPR 几乎全面领先
- **训练策略**：文档编码器冻结（2100 万段重编码成本太高），查询编码器持续更新
- **端到端训练**让检索器学会"找对生成器有用的文档"而非单纯语义相似

### 两种生成模式

| 模式 | 机制 | 特点 |
|------|------|------|
| **RAG-Sequence** | 整段回答绑定一篇文档 | 一致性高，多数 QA 任务略好 |
| **RAG-Token** | 每个 token 可换文档 | 信息利用率高 |

两种模式是开发者训练前选定，非模型自主切换。生产环境中更多用简单拼接方案。

## RAG 解决了 GPT-3 的三个痛点

| 痛点 | RAG 的解决方案 |
|------|---------------|
| **幻觉** | 答案绑定来源文档，减少编造 |
| **知识冻结** | 知识库可独立更新，不需要重训模型 |
| **不可追溯** | 每个回答可以附来源引用 |

有趣的是：RAG（2020.05）和 GPT-3（2020.05）同月发表，两条路线并行发展。

## 三篇论文的完整叙事

```
GPT-3（能力来源：175B 涌现）
  → RAG（知识来源：外部检索）
    → InstructGPT（对齐方向：RLHF 教模型听话）
```

三篇论文解决三个不同问题：**能不能做 → 知不知道 → 听不听话**。

## 局限

- 检索质量决定最终上限
- 检索与生成割裂（后代方案如 Self-RAG 改进）
- 多跳推理不行
- 计算开销：检索增加延迟
- 知识库维护成本

## See Also

- [GPT-3 论文](gpt3-paper.md) — LLM 能力的基础
- [InstructGPT 论文](instructgpt-paper.md) — 对齐训练
- [Applied LLMs](../llm-engineering/applied-llms.md) — RAG 工程实战（质量评估、混合搜索）
- [Building Effective Agents](../agent-engineering/building-effective-agents.md) — 增强型 LLM 中的 RAG 角色
- [12-Factor Agents](../agent-engineering/twelve-factor-agents.md) — 生产环境中 RAG 实现的工程规范
- [GStack](../agent-engineering/gstack.md) — RAG 在工具链中的最终产品化形态
