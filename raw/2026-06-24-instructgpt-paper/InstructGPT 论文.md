---
type: course
topic: InstructGPT / RLHF
source: arxiv:2203.02155
status: completed
created: 2026-06-18
title: "InstructGPT 论文"
---

# InstructGPT 论文学习课程

**论文：** _Training language models to follow instructions with human feedback_
**作者：** Long Ouyang, Jeff Wu, Xu Jiang 等（OpenAI）
**来源：** https://arxiv.org/abs/2203.02155

## 课程结构

| 课时    | 主题                              | 文件                                           |
| ----- | ------------------------------- | -------------------------------------------- |
| 第 1 课 | 全景概览 — 为什么大模型需要 RLHF            | [[lessons/0001-paper-overview.html]]         |
| 第 2 课 | SFT 详解 — 监督微调                   | [[lessons/0002-sft-explained.html]]          |
| 第 3 课 | RM 详解 — 奖励模型                    | [[lessons/0003-reward-model.html]]           |
| 第 4 课 | PPO 详解 — 强化学习优化                 | [[lessons/0004-ppo-optimization.html]]       |
| 第 5 课 | 局限与后续 — 从 InstructGPT 到 ChatGPT | [[lessons/0005-limitations-and-beyond.html]] |

## 核心收获

1. 大模型只学了"续写"，不是"听话"——更大不代表更对齐
2. RLHF 三步：SFT（手把手教）→ RM（学会分辨好坏）→ PPO（自我进化但有刹车）
3. 1.3B InstructGPT 在人类偏好上战胜 175B GPT-3——对齐比规模更重要
4. 6 个核心局限：盲从错误前提、过度谨慎、多约束退化、偏见未改善、可被对抗攻击、标注员偏好不代表全人类
5. ChatGPT = 同一套 RLHF 方法在大规模上的工程化落地

## 相关材料

- [[MISSION|学习目标]]
- [[RESOURCES|资源清单]]
- [[NOTES|教学笔记]]
- [[reference/glossary|术语表]]
- [[learning-records/|学习记录]]

## 关联 Wiki 页面

- [[instruction-following-and-rlhf]]
- [[instruction-following-cn]]
- [[ai-learning-roadmap-cn]]
