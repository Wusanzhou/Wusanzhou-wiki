# 完成第 1 课：核心心态 + Factor 1-3

用户理解了：
- 12-Factor Agents 的核心洞察：大多数生产 Agent 是确定性代码 + LLM 点缀，不是纯 Agent 循环
- 纯 "loop until done" 模式过不了 70-80% 的可靠性天花板
- Agent 的四个最简组件：prompt、switch 语句、累积上下文、for 循环
- Factor 1：自然语言→工具调用——LLM 只负责翻译，执行是确定性代码的活
- Factor 2：把 Prompt 当代码对待——版本控制、测试、迭代，不外包给框架黑盒
- Factor 3：掌控上下文窗口——自定义格式提高信息密度，LLM 是无状态函数，输入决定输出
- 与已学的 Building Effective Agents 的联系：两个指南相互补充，都说"从简单开始，Agent 是最后选择"

Evidence: 用户完成第 1 课三个测验。
Implications: 可以继续第 2 课（Factor 4-7）。
