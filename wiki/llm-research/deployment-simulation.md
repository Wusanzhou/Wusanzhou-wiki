# Deployment Simulation（部署模拟）

> Sources: OpenAI, 2026-06-16
> Raw: [Deployment Simulation](../../raw/2026-06-30-openai-news/2026-06-16-deployment-simulation.md); [OpenAI News RSS](../../raw/2026-06-30-openai-news/2026-06-30-openai-news-rss.xml)

## 概览

2026 年 6 月 16 日，OpenAI 推出了 **Deployment Simulation**（部署模拟）——一种通过模拟真实对话数据来预测 AI 模型发布前行为的方法。该技术旨在弥合实验室基准测试与生产环境行为之间的差距，提高安全评估的准确性。

## 方法

Deployment Simulation 通过回放和模拟来自真实用户交互的对话，评估候选模型在这些场景中的行为。这使安全团队能够：
- 检测仅在多轮、开放式交互中才出现的涌现行为
- 衡量在实际使用分布下的策略遵从性
- 识别静态基准测试遗漏的失效模式

## 意义

传统的发布后监控只有在用户暴露后才发现问题。Deployment Simulation 将安全信号前移到发布周期更早的阶段，使发布前评估更能预测真实世界的结果。该方法是 GPT-5.6 Sol 及未来前沿模型安全栈的一部分。

## 与其它安全工作的关系

Deployment Simulation 与 Frontier Governance Framework（2026 年 5 月）和第三方评估指南（也于 2026 年 5 月发布）互补，形成了三层安全评估策略：治理策略 → 模拟部署 → 第三方审计。

## 参见

- [GPT-5.6 Sol](gpt-5-6-sol.md) — 首个在其安全栈中使用 Deployment Simulation 的模型
- [GPT-3 Paper](gpt3-paper.md) — 使此类评估成为必要的 GPT 基础能力
- [InstructGPT Paper](instructgpt-paper.md) — 为安全评估奠定基础的 RLHF 对齐
