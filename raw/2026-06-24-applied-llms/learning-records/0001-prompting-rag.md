# 完成第 1 课：Tactical（上）— Prompting 与 RAG 实战

用户理解了：
- n-shot prompting 四则实战规则（n≥5、示例如生产分布、不一定要配对、含工具示例）
- Chain-of-Thought：把思考步骤写具体，不只是"想想步骤"，显著降低幻觉
- 结构化输入输出：Claude 偏爱 XML，GPT 偏爱 Markdown/JSON；用 Instructor/Outlines
- God Prompt 反模式：小 prompt 做好一件事，可拆分调试评估
- 上下文裁切：打印出来读一遍，凿掉多余的大理石
- RAG 质量三维度：相关性（MRR/NDCG）、信息密度（精炼不碎片）、详细度（信息完整）
- BM25 关键词搜索仍是有效基线，混合搜索最稳妥
- 长上下文模型不会取代 RAG，因为成本线性增长，检索+排序永远有价值

Evidence: 用户完成第 1 课四个测验。
Implications: 可以继续第 2 课（Tactical 下：工作流、评估、监控）。
