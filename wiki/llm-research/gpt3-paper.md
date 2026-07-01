# GPT-3 — Language Models are Few-Shot Learners

> Sources: Brown et al. (OpenAI), 2020; arXiv:2005.14165
> Raw: [课程主页](../../raw/2026-06-24-gpt3-paper/GPT-3 论文.md); [0001-gpt3-overview](../../raw/2026-06-24-gpt3-paper/learning-records/0001-gpt3-overview.md); [0002-in-context-learning](../../raw/2026-06-24-gpt3-paper/learning-records/0002-in-context-learning.md); [0003-capability-boundaries](../../raw/2026-06-24-gpt3-paper/learning-records/0003-capability-boundaries.md); [0004-full-narrative](../../raw/2026-06-24-gpt3-paper/learning-records/0004-full-narrative.md)

## Overview

GPT-3（175B 参数）的核心创新：证明了**规模本身就是一种能力**。不需要微调（fine-tuning），仅靠 prompt 中的示例就能完成新任务 —— 这种现象被称为上下文学习（In-Context Learning），是小模型不具备的涌现能力。

GPT-3 是 InstructGPT 的底座模型，也是现代 LLM 应用的能力基础。

## 核心概念

### 三种推理模式

| 模式 | 示例数量 | 说明 |
|------|---------|------|
| **Zero-Shot** | 0 | 只给任务描述，不给示例 |
| **One-Shot** | 1 | 给 1 个示例 |
| **Few-Shot** | 10-50 | 给多个示例，175B 时性能跃升 |

### 上下文学习 vs 微调

| 维度 | 上下文学习 | 微调 |
|------|-----------|------|
| 参数是否改变 | 不改变 | 改变 |
| 类比 | 看便利贴 | 改大脑结构 |
| 依赖 | 规模（175B 才涌现） | 标注数据 |
| 本质 | 不修改参数，靠 prompt 示例临时引导 | 修改模型权重 |

**注意区分两种"微调"**：
- **任务级微调**（GPT-3 消除的）：每个下游任务都要标注数据 + 训练
- **对齐级微调**（InstructGPT 引入的 SFT）：教模型"听话"，不是教具体任务

### 涌现能力

模型到 175B 时，few-shot 能力突然出现 —— 小模型（如 1.3B、13B）几乎没有。这不是渐进式提升，是相变。

## 能力边界

### 擅长（模式匹配极强）
- 翻译、问答、完形填空
- 新闻生成、摘要
- 单词 scramble / 算术（简单加法）

### 不擅长（逻辑推理极弱）
- 自然语言推理（NLI）
- 深度阅读理解
- 多步算术、物理常识推理

**数据污染问题**：测试集题目可能已被训练数据包含，模型可能在"回忆"而非"理解"。

## 从 GPT-3 到 ChatGPT 的完整叙事

```
GPT-3（能力来源：175B + 上下文学习）
  → InstructGPT（对齐方向：RLHF 教模型"听话"）
    → ChatGPT（工程落地：同方法规模化）
      → GPT-4（更大、更强）
```

ChatGPT 仍会编造事实的根因：GPT-3 本质是续写器不是数据库 + RLHF 只优化"好听"没优化"真实"。

## See Also

- [InstructGPT 论文](instructgpt-paper.md) — 从 GPT-3 到对齐训练
- [RAG 论文](rag-paper.md) — 解决 GPT-3 的知识静态问题
- [Applied LLMs](../llm-engineering/applied-llms.md) — Prompt 工程实战技巧
- [Building Effective Agents](../agent-engineering/building-effective-agents.md) — 如何在实际系统中使用 LLM
- [12-Factor Agents](../agent-engineering/twelve-factor-agents.md) — 生产级 LLM 应用的工程原则
 - [GStack](../agent-engineering/gstack.md) — 本论文能力在后代工具链中的最终工程形态
 - [GPT-5.6 Sol](gpt-5-6-sol.md) — 从 GPT-3 到 Sol 的进化终点
