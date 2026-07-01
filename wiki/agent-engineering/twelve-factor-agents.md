# 12-Factor Agents

> Sources: Dex (Humanlayer), 2025; GitHub: humanlayer/12-factor-agents
> Raw: [课程主页](../../raw/2026-06-24-12-factor-agents/12-Factor Agents.md); [0001-core-philosophy](../../raw/2026-06-24-12-factor-agents/learning-records/0001-core-philosophy.md); [0002-outputs-state-lifecycle](../../raw/2026-06-24-12-factor-agents/learning-records/0002-outputs-state-lifecycle.md); [0003-control-flow-errors](../../raw/2026-06-24-12-factor-agents/learning-records/0003-control-flow-errors.md); [0004-synthesis](../../raw/2026-06-24-12-factor-agents/learning-records/0004-synthesis.md)

## Overview

构建生产级 LLM 应用的 12 条工程原则。核心洞察：**大多数生产 Agent 是确定性代码 + LLM 点缀，不是纯 Agent 循环**。"loop until done" 模式过不了 70-80% 的可靠性天花板。

与 [Building Effective Agents](building-effective-agents.md) 互补：Anthropic 指南告诉你"该用什么"，12-Factor 告诉你"代码怎么写"。

## 12+1 Factor 速查

| # | Factor | 核心要点 |
|---|--------|---------|
| 1 | **自然语言→工具调用** | LLM 只负责翻译 intent → JSON，执行是确定性代码的活 |
| 2 | **Prompt 即代码** | 版本控制、测试、迭代，不外包给框架黑盒 |
| 3 | **掌控上下文窗口** | 自定义格式提高信息密度，LLM 是无状态函数 |
| 4 | **工具调用 = JSON + 确定性执行** | "做什么"由 LLM 决定，"怎么做"由你控制 |
| 5 | **统一执行/业务状态** | Thread 事件流是唯一数据源，可序列化/调试/分叉 |
| 6 | **launch/pause/resume API** | 最关键：在 LLM 选定工具后、执行前暂停 |
| 7 | **人类交互是工具调用** | LLM 始终输出 JSON，"找人"也是一种 intent |
| 8 | **不同 intent 不同控制流** | 查询→continue，需澄清→break 等人，高风险→break 等审批 |
| 9 | **错误压缩进上下文** | LLM 自愈，但限制连续错误次数（如 3 次），超限升级给人 |
| 10 | **3-10 步控制** | 上下文越短越可靠，即使 LLM 变强原则不变 |
| 11 | **任意触发源** | Slack/Cron/Webhook → 统一 RunAgent 入口 |
| 12 | **无状态 Reducer** | (state, event) → new_state，纯函数、可测试、可回放 |
| 13 | **预取** | 确定性代码猜到 LLM 要什么工具就直接调了塞上下文，省一次 LLM 来回 |

## Agent 的最简组件

```
prompt + switch 语句 + 累积上下文 + for 循环
```

不是复杂的自主推理 —— 本质是这四个元素的有序组合。

## 与 Building Effective Agents 的关系

| 维度 | Building Effective Agents | 12-Factor Agents |
|------|--------------------------|------------------|
| 侧重点 | 决策：该用什么模式 | 实现：代码怎么写 |
| 受众 | AI 从业者 | 软件工程师 |
| 类比 | 决策地图 | 施工图纸 |
| 共同点 | 简单优先、Agent 不是默认、重视上下文、需要护栏 |

两份指南合在一起，覆盖从决策到实现的完整链路。

## See Also

- [Building Effective Agents](building-effective-agents.md) — Anthropic 官方指南，决策层面
- [Applied LLMs](../llm-engineering/applied-llms.md) — 工程实战技巧
- [GPT-3 论文](../llm-research/gpt3-paper.md) — 理解 LLM 能力本质
- [InstructGPT 论文](../llm-research/instructgpt-paper.md) — RLHF 对齐训练
 - [GStack](gstack.md) — Garry Tan 的 Claude Code 技能套件，多项 Factor 的生产级实现
 - [OpenAI Agents Research](openai-agents-research.md) — 实证研究验证了多项 Factor 的实际价值
