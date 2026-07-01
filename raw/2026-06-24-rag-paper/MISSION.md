# Mission: 理解 RAG 论文（arXiv:2005.11401）

## Why
前两门课学完了 GPT-3（预训练知识）和 InstructGPT（对齐训练），但两者都无法解决一个问题：模型的知识是静态的、训练后就冻结了。RAG 是解决这个问题的核心方案——给模型接上外部知识库。工作需要理解 RAG 的原理和它如何应用于实际系统。

## Success looks like
- 能解释 RAG 的两部分（检索器 + 生成器）各自做什么、怎么配合
- 能说清楚参数记忆和非参数记忆的区别
- 能理解 RAG 为什么能减少幻觉
- 能串联 GPT-3 → RAG → InstructGPT，理解三者解决了什么不同的问题

## Constraints
- 教学语言：中文
- 学员已完成 GPT-3 和 InstructGPT 课程
- 不需要深入到 DPR 和 BART 的架构细节

## Out of scope
- DPR（Dense Passage Retriever）的数学
- BART 的架构细节
- FAISS 向量索引的实现
