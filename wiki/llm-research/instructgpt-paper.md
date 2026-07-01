# InstructGPT — Training Language Models to Follow Instructions with Human Feedback

> Sources: Ouyang et al. (OpenAI), 2022; arXiv:2203.02155
> Raw: [课程主页](../../raw/2026-06-24-instructgpt-paper/InstructGPT 论文.md); [0001-big-picture](../../raw/2026-06-24-instructgpt-paper/learning-records/0001-big-picture.md); [0002-sft](../../raw/2026-06-24-instructgpt-paper/learning-records/0002-sft.md); [0003-reward-model](../../raw/2026-06-24-instructgpt-paper/learning-records/0003-reward-model.md); [0004-ppo](../../raw/2026-06-24-instructgpt-paper/learning-records/0004-ppo.md); [0005-limitations](../../raw/2026-06-24-instructgpt-paper/learning-records/0005-limitations.md)

## Overview

InstructGPT 解决了 GPT-3 的核心问题：**更大 ≠ 更对齐**。GPT-3 学了"续写"，没学"听话"——用户问"怎么做 A"，GPT-3 可能输出"怎么做 B"甚至编造。InstructGPT 通过 RLHF（基于人类反馈的强化学习）教模型理解并遵循人类意图。

**关键结论：1.3B 参数的 InstructGPT 在人类偏好上战胜 175B 参数的 GPT-3 —— 对齐比规模更重要。**

## RLHF 三步流程

```
SFT（手把手教）→ RM（学会分辨好坏）→ PPO（自我进化但有刹车）
```

### Step 1: SFT（监督微调）

- **数据**：40 个标注员写了 ~13K 条 (prompt, 理想回答) 示范
- **本质**：给模型看"题目 + 标准答案"，让它模仿
- **局限**：1.3 万条数据覆盖不了用户的无穷问题，且只学到了一种"好"的方式
- **关键理解**：SFT 是微调的一种，但微调不只有 SFT

### Step 2: RM（奖励模型）

- **核心洞察**：排序比打分更稳定。人的绝对打分不一致，但"A 比 B 好"的判断很稳定
- **训练数据**：SFT 模型生成多个回答 → 标注员排序 → 拆成成对比较 → ~33K 条
- **作用**：RM 是人类替身 —— PPO 需要几十万轮打分，人类速度不够
- **关键理解**：RM 分数只有相对意义，没有绝对值意义

### Step 3: PPO（强化学习优化）

- **强化学习本质**：做动作 → 得奖励 → 调整行为 → 反复循环
- **PPO 解决的核心问题**：防止"奖励黑客"——模型找捷径骗 RM 高分但输出无用
- **KL 散度惩罚 = 刹车**：防止模型离开 SFT 太远
- **PPO-ptx**：混入原始预训练任务，维持基本功（缓解"对齐税"）

### 对齐税

对齐训练后，传统 NLP 任务性能会回退。PPO-ptx 通过混入预训练数据来缓解，但不能完全消除。

## 6 个核心局限

| 局限 | 说明 |
|------|------|
| 盲从错误前提 | 用户假设错了，模型跟着错 |
| 过度谨慎 | 安全考虑导致拒绝合理请求 |
| 多约束退化 | 复杂指令中部分约束被忽略 |
| 偏见未改善 | RLHF 没有解决训练数据中的偏见 |
| 可被对抗攻击 | 精心设计的 prompt 可绕过对齐 |
| 标注员偏差 | 40 人的偏好不代表全人类 |

ChatGPT = 同一套 RLHF 方法在大规模上的工程化落地，非推翻重来。

## See Also

- [GPT-3 论文](gpt3-paper.md) — InstructGPT 的底座模型
- [RAG 论文](rag-paper.md) — 知识检索增强
- [Building Effective Agents](../agent-engineering/building-effective-agents.md) — 如何组合这些能力
- [Applied LLMs](../llm-engineering/applied-llms.md) — Prompt 工程实战
- [12-Factor Agents](../agent-engineering/twelve-factor-agents.md) — RLHF 对齐后，确定性代码 + LLM 点缀的工程实现
- [GStack](../agent-engineering/gstack.md) — 对齐技术在工具链中的最终落地形态
