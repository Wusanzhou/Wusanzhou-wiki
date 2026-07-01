# Phase 2 Week 1：ReAct 模式从零构建

## 本周目标
写一个不依赖任何框架的 ReAct Agent，能自己决定调用什么工具、处理工具的返回、最终完成任务。

## 什么是 ReAct

ReAct（Reasoning + Acting）是 Agent 最基础的循环模式。它的结构就是一个三层循环：

```
Thought   ← "我需要查用户信息，用 search_user 工具"
Action    ← 调用 search_user(id=42)
Observation ← 返回 {"name": "张三", "role": "admin"}
    │
    ▼
Thought   ← "用户是 admin，我需要查他的权限配置"
Action    ← 调用 get_permissions(role="admin")
Observation ← 返回 [...]
    │
    ▼
... 重复直到能生成最终回答
```

没有 framework、没有黑盒。就是 LLM 输出 JSON → 代码解析 → 执行 → 把结果塞回上下文 → LLM 继续。

## Step 1：理解循环（15 分钟）

读一遍上面这个结构。本质就三层：

1. LLM 输出格式化的 action（工具名 + 参数）
2. 你的代码解析 JSON，执行对应函数
3. 把结果追加到消息列表，继续问 LLM

## Step 2：选场景（5 分钟）

选一个你需要让 Agent 做的事。不需要复杂，但要涉及"需要查信息才能决定下一步"。

建议的起步场景（三选一）：

- **代码仓库分析器** — 给它一个目录路径，让它探索项目结构、读关键文件、输出架构说明
- **API 调试助手** — 给它 curl 命令，它执行、分析返回、决定下一步查什么
- **你自己的一个工作中场景**

如果你没想好，就用**代码仓库分析器**——最简单，不依赖外部 API。

## Step 3：构建基础工具集（周末前完成）

写 2-3 个工具函数，比如：

```
list_files(path)   → 列出目录下的文件
read_file(path)    → 读取文件内容
grep_code(pattern) → 搜索代码匹配
```

每个工具写成普通函数。不需要框架，纯 JavaScript/TypeScript 函数即可。

## Step 4：构建 ReAct 循环（完成上面之后）

核心代码骨架：

```typescript
const messages = [{ role: "user", content: prompt }];
const tools = { list_files, read_file, grep_code };

while (true) {
  const response = await llm(messages, { tools: Object.keys(tools) });
  const action = parseAction(response);  // 从 LLM 输出提取 { tool, args }
  
  if (action.type === "final_answer") {
    console.log(action.answer);
    break;
  }
  
  const observation = await tools[action.tool](...action.args);
  messages.push({ role: "tool", content: JSON.stringify(observation) });
}
```

这就够了。8 个 key 行的 Agent。

## 本周交付物

一个可运行的项目，包含：
- `agent.ts` — ReAct 循环（约 20-30 行）
- `tools.ts` — 工具函数
- `README.md` — 使用方法
- 运行一次的结果截图或输出

## 想更深入

如果你做完基础循环觉得太简单，可以：
- 加上最大步数限制（防死循环）
- 加上 parse action 失败的重试逻辑
- 让 LLM 输出的 action 包含"思考过程"（Thought 字段），提高可解释性
