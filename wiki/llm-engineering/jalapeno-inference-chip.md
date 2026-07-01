# Jalapeño 推理芯片

> Sources: OpenAI, 2026-06-24
> Raw: [OpenAI and Broadcom Jalapeño Chip](../../raw/2026-06-30-openai-news/2026-06-24-jalapeno-inference-chip.md); [OpenAI News RSS](../../raw/2026-06-30-openai-news/2026-06-30-openai-news-rss.xml)

## 概览

2026 年 6 月 24 日，OpenAI 和 Broadcom 宣布了 **Jalapeño**，一款为 LLM 推理定制的 AI 芯片。该芯片旨在提升 OpenAI 生产 AI 系统的性能、效率和规模。

## 设计理念

Jalapeño 专门针对 Transformer 推理工作负载进行了优化，与通用 AI 加速器（NVIDIA GPU、Google TPU）的区别在于：
- **内存架构**针对注意力机制的独特内存访问模式进行了调整
- **精度灵活性**支持混合精度推理（FP8、FP4、INT8），不损失吞吐量
- **吞吐密度**最大化服务工作负载的 tokens-per-second-per-watt

## 战略意义

该芯片降低了对第三方推理硬件的依赖，使 OpenAI 能够更好地控制从 GPT-5.6 Sol 开始的模型服务成本性能曲线。这也标志着 OpenAI 的垂直整合战略——从模型架构到硅片的全栈控制。

## 行业背景

Jalapeño 加入了主要 AI 公司的定制 AI 推理芯片浪潮（Amazon 的 Trainium/Inferentia、Google 的 TPU、Meta 的 MTIA），反映了行业的共识：通用 GPU 在 Transformer 工作负载上留下了显著的效率提升空间。

## 参见

- [GPT-5.6 Sol](../llm-research/gpt-5-6-sol.md) — 为该代模型设计的推理硬件
- [Applied LLMs](applied-llms.md) — 推理成本对 LLM 产品的实际影响
