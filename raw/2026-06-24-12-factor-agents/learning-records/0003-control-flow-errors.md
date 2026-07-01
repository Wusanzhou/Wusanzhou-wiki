# 完成第 3 课：Factor 8-10 + 13

用户理解了：
- Factor 8：不同 intent 走不同控制流——查询类 continue、需澄清 break 等人、高风险 break 等审批。在 LLM 选工具后、执行前暂停是最关键的控制点
- Factor 9：错误压缩进上下文让 LLM 自愈，但必须限制连续错误次数（如3次），超过就升级给人，防止自旋
- Factor 10：Agent 控制在 3-10 步，上下文越短越可靠。即使 LLM 变强，原则不变——待在模型能力边界上
- Factor 13：预取——确定性代码能猜到 LLM 会调什么工具就直接调了塞上下文，省一次 LLM 来回

Evidence: 用户完成第 3 课四个测验。
Implications: 最后一课——Factor 11-12 + 与 Building Effective Agents 全面对比。
