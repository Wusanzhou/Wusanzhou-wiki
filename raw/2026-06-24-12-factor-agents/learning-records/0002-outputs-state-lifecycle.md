# 完成第 2 课：Factor 4-7

用户理解了：
- Factor 4：工具调用 = LLM 输出 JSON + 确定性代码执行。"做什么"由 LLM 决定，"怎么做"由你控制
- Factor 5：统一执行状态和业务状态——Thread 事件流是唯一数据源，序列化/调试/分叉都简单
- Factor 6：Agent 需要 launch/pause/resume API，最关键的是在 LLM 选定工具后、执行前暂停
- Factor 7：人类交互建模为工具调用——LLM 始终输出 JSON，"找人说话"也是一种 intent。支持外循环 Agent

Evidence: 用户完成第 2 课四个测验。
Implications: 可以继续第 3 课（Factor 8-10 + 13）。
