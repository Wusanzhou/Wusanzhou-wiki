# 用户的 LLM Wiki + Obsidian 先验知识

## 已知知识

用户已经通过 6 个 teach 课程建立了扎实的 LLM 理论知识基础（GPT-3、InstructGPT、RAG、Building Effective Agents、12-Factor Agents、Applied LLMs）。

用户已搭建完整的 LLM Wiki 基础设施：`raw/` 存放原始资料（7 个 topic 目录），`wiki/` 存放编译后的知识文章（4 个 topic、7 篇文章），`CLAUDE.md` 定义了完整的工作流 schema（ingest、query、lint 三操作），`references/` 包含文章、索引、日志、存档四种模板。

Obsidian 已配置完毕：graph view、backlinks、canvas、daily notes、templates、tag pane、properties 等核心插件已启用。Claudian 社区插件已安装，但用户尚未在实战中使用。

## 知识缺口

用户理解了 LLM Wiki 的概念（三层架构、三种操作），但没有实际操作经验。Wiki 中的 7 篇文章和 6 门课程都是由 LLM 在前序会话中自动构建的，用户作为"读者"而非"指导者"参与。

核心缺口：不知道从"打开 Claude Code"开始，日常怎么用这套系统。需要从"概念理解"过渡到"可独立执行的日常操作"。

## 对教学的影响

- 不需要再讲架构概念和设计哲学——用户已经通过 CLAUDE.md 和 wiki 文章理解
- 重点放在操作流程和肌肉记忆——每课要有可执行的具体步骤
- 第一课必须回答"打开 Claude Code 后做什么"这个根本问题
- 后续课程可以逐步深入各个操作的细节和技巧
