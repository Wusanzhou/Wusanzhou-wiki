# Skills vs Agent：工作流与自主决策的边界

> Sources: [Building Effective Agents](building-effective-agents.md); [12-Factor Agents](twelve-factor-agents.md); [GStack](gstack.md); [Codex skill-creator](../../raw/2026-06-24-knowledge-management/2026-04-02-karpathy-llm-wiki.md)
> Archived: 2026-06-29

## Overview

Codex Skills + gstack 覆盖了大部分开发流程，以至于会让人疑惑："Agent 模式还有什么优势？" 答案是：**Skills 让你高效地做已知的事，Agent 让你探索未知的事。** 两者是互补而非替代。同时，Codex 自带的 skill-creator 系统化实践了 12-Factor Agents 中关于上下文管理、NL→工具映射和有限步骤的核心思想，但聚焦在"编写知识 artifact"而非"搭建执行引擎"的不同层面。

## Skills 的边界

Skills 本质是 Building Effective Agents 定义的五种 Workflow 模式的工具化实现。以 gstack 为例：

```
Think → Plan → Build → Review → Test → Ship → Reflect
```

七个阶段全是**预定义的路径**。每个 stage 调用特定 specialist，输入输出格式固定。这是 Workflow 的核心特征：步骤可预测，路径确定，可靠性高。

## Agent 的独特价值

gstack 中最接近 Agent 模式的两个技能：

- **`/investigate`** — 调试。你不知道 bug 在哪、要查几个文件、试几次。路径是 LLM 动态探索出来的
- **`/office-hours`** — 头脑风暴。你不知道什么方向会出结果

两者的共同特征：**你无法预写步骤。**

## Workflow vs Agent 对照

| 维度 | Skills（Workflow） | Agent |
|------|-------------------|-------|
| 路径 | 预定义 | 动态探索 |
| 可靠性 | 高，可预测 | 中，可能走偏 |
| 上下文深度 | 有限，按阶段传递 | 持续累积 |
| 适合场景 | 你知道怎么做的流程 | 你不知道怎么做的事 |
| 错误模式 | 某一步失败，可回退 | 连续多步方向漂移 |
| gstack 例子 | review、ship、qa | investigate、office-hours |

## skill-creator 如何践行 12-Factor 思想

Codex 内置的 skill-creator 并非直接实现 12-Factor，但两者共享深层设计理念：

### 强对齐（Factor 1 / 2 / 3 / 10）

- **NL→工具调用**：SKILL.md 的 description 作为自然语言触发，body 指导工具调用，`scripts/` 作为确定性执行
- **Prompt 即代码**：Skills 本质就是 prompt + 脚本 + 引用文件的版本化包
- **掌控上下文窗口**：三级渐进加载（metadata → body → references）比 12-Factor "自定义格式提高信息密度" 更系统化
- **3-10 步控制**：明确要求 SKILL.md 控制在 500 行以内，复杂流程拆到 reference/ 里

### 不在 scope 的部分（Factor 5 / 6 / 7 / 9 / 12）

skill-creator 是**编写知识 artifact** 的框架，不涉及运行时状态管理、生命周期、人类交互循环、错误处理和状态机 reducer。这些是执行引擎（Codex 本身或 12-Factor 的 Agent 框架）的职责。

### 独特贡献

skill-creator 比 12-Factor 更激进地实践了"context window 是公共资源"的思想——三级渐进披露被做成了系统化的设计模式（高自由度/中自由度/低自由度），这是 12-Factor 没展开讲但本质相通的地方。

## 实际启示

- **日常开发**：用 Skills。已知流程，可靠高效
- **遇到"这个技能没覆盖"**：进 Agent 模式，让 LLM 探索
- **写新 Skill 时**：skill-creator 天然吸收了 12-Factor 上下文管理思想，但要自己补 Factor 6/9（暂停审批、错误压缩）等生产级细节

## See Also

- [Building Effective Agents](building-effective-agents.md) — Workflow vs Agent 的定义来源
- [12-Factor Agents](twelve-factor-agents.md) — 生产级 LLM 应用工程原则
- [GStack](gstack.md) — Skills-as-Workflow 的具体实现
- [LLM Wiki](../knowledge-management/llm-wiki.md) — Karpathy 的 LLM-maintained knowledge base 模式
