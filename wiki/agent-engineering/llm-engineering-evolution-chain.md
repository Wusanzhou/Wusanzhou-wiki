# LLM 工程进化链条：从 GPT-3 到 GStack

> Sources: [GPT-3 论文](../llm-research/gpt3-paper.md); [RAG 论文](../llm-research/rag-paper.md); [InstructGPT 论文](../llm-research/instructgpt-paper.md); [Applied LLMs](../llm-engineering/applied-llms.md); [Building Effective Agents](building-effective-agents.md); [12-Factor Agents](twelve-factor-agents.md); [GStack](gstack.md)
> Archived: 2026-06-27

## Overview

从 GPT-3 到 gstack，整个进化链条围绕一个核心问题展开：先让模型"能做"，再让它"知道"，然后让它"听话"，最后教人"怎么用"，直至把整套方法工具化。七步层层叠加，每层解决一个独立问题，叠加后构成完整的 LLM 工程体系。

## 七步进化链

**GPT-3（2020）→ 能力来源**
175B 参数证明了规模本身就是一种能力。不修改参数、仅靠 prompt 中的示例就能完成新任务 —— In-Context Learning 在小模型上没有。但它不听话、会编造、知识冻结在训练截止日。

**RAG（2020）→ 知识来源**
同月发表的 RAG 给 LLM 接上外部知识库。模型不再是纯靠记忆回答，而是现场"翻书" —— 检索器找文档，生成器合成答案。解决了 GPT-3 的三个痛点：幻觉、知识冻结、不可追溯。

**InstructGPT（2022）→ 对齐方向**
GPT-3 学了续写，没学听话。RLHF 三步流水线（SFT → Reward Model → PPO）教会模型遵循人类意图。核心结论：1.3B 的对齐模型在人类偏好上打败 175B 的未对齐 GPT-3 —— 对齐比规模更重要。

**Applied LLMs（2024）→ 工程实战**
六位从业者的一年经验系统化：prompt 不是玄学而是可学技能、RAG 质量三要素（相关性/信息密度/详细度）、没有评估体系就没有迭代方向。连接理论与实践的工程手册。

**Building Effective Agents（2024）→ 决策框架**
Anthropic 官方指南定下核心原则：Prompt → RAG → Workflow → Agent，从简单到复杂逐级升级。五种工作流模式覆盖预定义路径，真正的自主 Agent 是最后手段。这是"该用什么"的决策地图。

**12-Factor Agents（2025）→ 实现规范**
12+1 条生产级工程原则。核心洞察：大多数生产 Agent 是确定性代码 + LLM 点缀，不是纯 Agent 循环。"loop until done" 过不了 70-80% 的可靠性天花板。这是"代码怎么写"的施工图纸。

**GStack（2026）→ 工具化终点**
YC CEO Garry Tan 把以上原则全部实现为 23 个角色化 skills + Think→Plan→Build→Review→Test→Ship→Reflect 的 sprint 流程。结构化角色 + 流程串联，把 Claude Code 从对话式编程助手变成一支虚拟工程团队。Karpathy 四失败模式全覆盖。

## 链条的内在逻辑

三条并行的演进线索，在 gstack 汇合：

| 线索 | 演进路径 | gstack 对应 |
|------|---------|------------|
| **模型能力** | GPT-3 → RAG → InstructGPT | 底座假设已解决，focus 全在工程层 |
| **方法论** | Applied LLMs → Building Effective Agents → 12-Factor Agents | 评估驱动开发、简单优先、错误压缩等原则直接编码进 skills |
| **工具化** | 空白 prompt → 结构化 prompt → 角色化 skills | 23 个角色串联的完整 sprint，每个 skill 的输出是下一个的输入 |

核心洞察：这个链条不是替换关系，而是层层叠加。GPT-3 的能力是地基，RAG 加上知识层，InstructGPT 加上对齐层，Applied LLMs 加上工程层，两份 Agent 指南加上决策和实现层，gstack 把它们全部封装成可复用、可组装的工具集。

## See Also

- [Building Effective Agents](building-effective-agents.md)
- [12-Factor Agents](twelve-factor-agents.md)
- [GStack](gstack.md)
- [GPT-3 论文](../llm-research/gpt3-paper.md)
- [InstructGPT 论文](../llm-research/instructgpt-paper.md)
- [RAG 论文](../llm-research/rag-paper.md)
- [Applied LLMs](../llm-engineering/applied-llms.md)
