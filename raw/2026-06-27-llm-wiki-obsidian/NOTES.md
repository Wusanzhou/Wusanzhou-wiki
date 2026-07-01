# 教学笔记

## 用户偏好
- 教学语言：中文
- 风格：实际操作演练 > 模块化分步教学 > 先理念后练习
- 每课控制在 10-15 分钟
- 喜欢互动元素（quiz）

## 用户现状
- wiki 基础设施已完善（7 篇文章，4 个专题）
- Obsidian 已配置好（graph、backlinks、canvas、daily notes、templates、sync）
- Claudian 插件已安装
- 6 个 teach 课程已完成（building-effective-agents、12-factor-agents、applied-llms、gpt3-paper、instructgpt-paper、rag-paper）
- 痛点：知道概念但不知道实际操作的第一步行

## 教学策略
- 每课从一个真实场景出发，让用户跟着操作
- 多用"打开 Claude Code，输入这个命令"式的具体指令
- 知识只在需要使用时才讲，不提前灌输
- 每课结束后给一个真实任务完成

## 已规划课程
1. [[lessons/0001-daily-workflow-loop.html|日常工作流全景]] — ✅ 已完成（2026-06-24）
2. Ingest 深度 — 如何高效地摄入新内容，控制质量
3. Query 的艺术 — 提出好问题，让 wiki 发挥价值
4. Archive 与知识复利 — 把对话变成永久的 wiki 页面
5. Lint 与 wiki 健康 — 定期维护，保持 wiki 质量
6. Obsidian 探索技巧 — graph view、backlinks、Dataview 实战
7. 深度研究工作流 — 以 weeks/months 为周期的研究实践

## 实战中暴露的问题（2026-06-24）
- Obsidian graph view 用描述性文件名 > 用 index.md；按 path 建 colorGroups 效果最好
- Wikilinks 要带 .html 扩展名才能链接到课件（默认只匹配 .md）
- 批量改名务必用 `find -print0 | xargs -0`，否则空格文件名会被静默跳过
- 详见 [[../../learning-records/0002-obsidian-graph-naming|Learning Record 0002]]
- 2026-06-29: 用户指出后面的课程不要过多使用 gstack 例子。gstack 已 ingest 进 wiki 但用户尚未作为课程学习过。课程例子应优先使用用户已学的内容：LLM Wiki 操作经验、Building Effective Agents、12-Factor Agents、Applied LLMs、三篇论文（GPT-3 / InstructGPT / RAG）。
