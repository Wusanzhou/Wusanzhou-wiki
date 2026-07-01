# Building Effective Agents

> Sources: Anthropic (Erik Schluntz & Barry Zhang), 2024-12
> Raw: [课程主页](../../raw/2026-06-24-building-effective-agents/Agents 构建指南.md); [0001-simplicity-first](../../raw/2026-06-24-building-effective-agents/learning-records/0001-simplicity-first.md); [0002-workflow-patterns-1](../../raw/2026-06-24-building-effective-agents/learning-records/0002-workflow-patterns-1.md); [0003-workflow-patterns-2](../../raw/2026-06-24-building-effective-agents/learning-records/0003-workflow-patterns-2.md); [0004-grand-synthesis](../../raw/2026-06-24-building-effective-agents/learning-records/0004-grand-synthesis.md); [0005-pattern-matching-drill](../../raw/2026-06-24-building-effective-agents/learning-records/0005-pattern-matching-drill.md)

## Overview

Anthropic 官方 Agent 构建指南。核心原则：**从简单开始，逐级升级**。增强型 LLM（检索 + 工具 + 记忆）已经能解决大部分问题，真正的 Agent（自主循环决策）是最后手段，不是默认选项。

## 核心原则：简单优先

```
Prompt → RAG → Workflow → Agent
（简单 ──────────────────────→ 复杂）
```

每加一层复杂度，引入新的失败模式。先问"最简单的能解决问题吗"，不要一上来就建 Agent。

## 增强型 LLM

在基础 LLM 上叠加三个能力，不改变"一问一答"的本质：

| 能力 | 作用 |
|------|------|
| **检索（RAG）** | 接外部知识库，解决知识静态问题 |
| **工具调用** | 让 LLM 调用 API、查数据库、执行操作 |
| **记忆** | 跨轮次保留上下文 |

## 五种工作流模式

Workflow = 预定义路径，步骤可预测，每个环节有明确输入输出。

| 模式 | 机制 | 适用场景 |
|------|------|---------|
| **提示链** | A→B→C 顺序执行，中间插门控校验 | 任务可分解为固定步骤 |
| **路由** | 先分类再分叉，可按任务类型或难度分流 | 不同问题需要不同处理策略 |
| **并行化（分段）** | 互不依赖的子任务同时跑 | 独立子问题的加速 |
| **并行化（投票）** | 同一任务多视角审查 | 提置信度、防遗漏 |
| **编排器-工作者** | 中央 LLM 动态分解 → 分派 worker → 汇总 | 任务可分解但分解方式因输入而异 |
| **评估器-优化器** | 生成 → 评估 → 改进 → 循环 | 需要迭代打磨的质量要求 |

## Agent：最后的选项

**触发条件**：五种模式都不够用，步骤不可预测，需要 LLM 自主决定下一步做什么。

**代价**：更高成本 + 错误复合累积。Agent 的每一步决策都是不确定性来源，多步叠加后可靠性急剧下降。

## 完整知识地图

四层架构，从底层到应用：

| 层 | 内容 | 解决的问题 |
|----|------|-----------|
| **底座** | GPT-3 — 规模和涌现能力 | 模型"能不能做" |
| **知识** | RAG — 检索增强生成 | 模型"知不知道" |
| **对齐** | InstructGPT — RLHF | 模型"听不听话" |
| **工程** | Building Effective Agents | 实际"怎么组合" |

## 常见混淆点

容易混淆的模式辨别：
- **提示链 vs 路由**：链是串行工序，路由是分类分叉
- **评估器 vs 编排器**：评估器判断质量 → 迭代改进；编排器拆解任务 → 分配工人
- **编排器 vs Agent**：编排器的分解方式可预测，Agent 的下一步不可预测
- **评估器 vs Agent**：评估器有明确的质量标准在循环判断，Agent 自主决定方向

## See Also

- [12-Factor Agents](twelve-factor-agents.md) — 互补指南：Anthropic 是决策地图（该用什么），12-Factor 是施工图纸（代码怎么写）
- [GPT-3 论文](../llm-research/gpt3-paper.md) — 底座模型的涌现能力来源
- [InstructGPT 论文](../llm-research/instructgpt-paper.md) — RLHF 对齐训练
- [RAG 论文](../llm-research/rag-paper.md) — 检索增强生成
- [Applied LLMs](../llm-engineering/applied-llms.md) — 工程实战手册
 - [GStack](gstack.md) — Garry Tan 的 23 角色 Claude Code 技能套件，本指南原则的工具化实现
 - [OpenAI Agents Research](openai-agents-research.md) — 实证研究：Agent 如何扩展工作边界
 - [Codex-maxxing](codex-maxxing.md) — 长久运行 Codex 的实用技巧
 - [OpenAI acquires Ona](openai-acquires-ona.md) — 持久化 Agent 环境基础设施
