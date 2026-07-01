# GStack — Garry Tan's AI Software Factory

> Sources: Garry Tan (YC President & CEO), 2026; GitHub: garrytan/gstack
> Raw: [2026-06-24-gstack](../../raw/2026-06-24-gstack.md)

## Overview

GStack 是 Y Combinator CEO Garry Tan 开源的 AI 软件工厂——**40+ 角色化 skills + 深度工具链**，把 Claude Code 从对话式编程助手转变为一支虚拟工程团队。核心理念：不给 AI 空白 prompt，而是给它结构化角色、可重复流程和持久化浏览器。

Garry Tan 业余时间（全职运营 YC）60 天内交付了 3 个生产服务和 40+ 个功能。按逻辑代码变更计算，2026 年产出速度是 2013 年的 **~810 倍**。

gstack 的核心流程是 **Think → Plan → Build → Review → Test → Ship → Reflect**，每个 skill 的输出是下一个的输入。配合 Conductor 可同时运行 10-15 个并行 sprint。

## Builder Ethos

gstack 的每个 skill 都内嵌了三项设计原则。

### Boil the Ocean

"不要煮沸海洋"在 AI 时代已成为借口。当完整实现只比捷径多花几分钟时，永远选择完整。Completeness is cheap —— 70 行代码差等于 AI 编码的几秒钟。目标不是"做够 90%"，而是煮沸每一片湖水（boilable unit），最终煮沸整片海洋。唯一的例外是真正无关的工作（如跨季度平台迁移）。

**反模式：**"B 方案覆盖 90% 且代码更少"（如果 A 方案只多 70 行，选 A）；"测试推迟到后续 PR"；"这需要 2 周"（应该说：2 周人力 / ~1 小时 AI）。

### Search Before Building

1000x 工程师的第一反应是"有人解决过这个问题吗？"三层知识：

- **Layer 1: Tried and true** —— 标准模式、经过实战验证的方案。风险不是你不知道，而是你假设显而易见的答案总是对的。
- **Layer 2: New and popular** —— 当前最佳实践、博客、生态趋势。需要批判性地审视——人类有从众心理。
- **Layer 3: First principles** —— 基于具体问题的原创推理。最有价值。最好的项目既避免重复造轮子（Layer 1），又在分布外做出 brilliant 的观察（Layer 3）。

真正的"Eureka 时刻"是：理解大家为什么这么做，然后用第一性原理质疑他们的假设，发现常规做法根本是错的。

### User Sovereignty

AI 模型推荐，用户决定——这条规则凌驾于所有其他规则之上。两个模型都同意的事仍然是强信号，不是命令。用户总是拥有模型缺乏的上下文：领域知识、商业关系、战略时机、个人品味。正确的模式是生成-验证循环：AI 生成建议，用户验证和决定。AI 绝不能因为自信就跳过验证步骤。

**反模式：**"外部声音是对的，所以我直接采纳"（应该呈现并询问）；"两个模型都同意所以一定正确"（同意是信号，不是证据）。

## The Sprint: Think → Plan → Build → Review → Test → Ship → Reflect

gstack 按 sprint 阶段组织。结构不是约束，是信息传递通道。

| 阶段 | 核心 Skills | 职责 |
|------|------------|------|
| **Think** | `/office-hours`, `/spec` | 需求挖掘、问题重构、可执行 spec 编写 |
| **Plan** | `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`, `/plan-devex-review`, `/autoplan` | CEO（范围/愿景）、Eng Manager（架构/图）、Designer（体验评分）、DX Lead（开发者体验）四视角审查 |
| **Build** | `/design-shotgun`, `/design-html`, `/design-consultation` | 可视化探索 → 生产级 HTML |
| **Review** | `/review`, `/codex`, `/cso` | Staff Engineer 审查 + OpenAI Codex 独立第二意见 + OWASP/STRIDE 安全审计 |
| **Test** | `/qa`, `/qa-only`, `/browse`, `/design-review` | 真实浏览器端到端测试 + 视觉审计 |
| **Ship** | `/ship`, `/land-and-deploy`, `/canary` | 测试 → 覆盖率审计 → PR → 合并 → 部署 → 生产验证 + 监控 |
| **Reflect** | `/retro`, `/document-release`, `/learn`, `/diagram`, `/make-pdf` | 周回顾、自动文档、跨 session 学习、图表/PDF 输出 |

### Review Readiness Dashboard

每次审查（CEO、Eng、Design、DX）后显示仪表盘，标明哪些审查是必须的、哪些可跳过：

```
+====================================================================+
|                    REVIEW READINESS DASHBOARD                       |
+====================================================================+
| Review          | Runs | Last Run            | Status    | Required |
|-----------------|------|---------------------|-----------|----------|
| Eng Review      |  1   | 2026-03-16 15:00    | CLEAR     | YES      |
| CEO Review      |  1   | 2026-03-16 14:30    | CLEAR     | no       |
| Design Review   |  0   | —                   | —         | no       |
+--------------------------------------------------------------------+
| VERDICT: CLEARED — Eng Review passed                                |
+====================================================================+
```

### Which review should I use?

| 构建目标 | 规划阶段（编码前） | 上线后审计 |
|---------|-----------------|-----------|
| **最终用户**（UI、Web 应用、移动端） | `/plan-design-review` | `/design-review` |
| **开发者**（API、CLI、SDK、文档） | `/plan-devex-review` | `/devex-review` |
| **架构**（数据流、性能、测试） | `/plan-eng-review` | `/review` |
| **全部** | `/autoplan` | — |

## Skill Deep Dive

### Think 阶段

**`/office-hours`** —— YC Office Hours 模式。起点，不以 feature request 为准。两个模式：

- **Startup 模式** —— 六道强制性问题（需求真实性、现状、绝望特异性、最窄楔子、观察与惊喜、未来适配），源自 YC 合伙人评估产品的标准。如果不确定具体某个活人需要你的产品，这就是在写代码前最重要的事。
- **Builder 模式** —— 为黑客松、副项目、学习而生。帮助找到 idea 最酷的版本。

真实案例：用户说"我想建一个多 Google 日历的每日简报应用"。Skill 回来说："我要挑战你的框架——你描述的不是日历应用，而是**个人首席参谋 AI**。"然后提取了用户自己都没意识到的 5 个能力需求。设计文档输出到 `~/.gstack/projects/`，直接喂给后续 skill。

**`/spec`** —— 五阶段精确可执行 spec：why → scope → technical（必须读代码）→ draft → file。Codex 质量门禁（低于 7/10 阻断输出）。可选 `--execute` 在新 worktree 中 spawn Claude Code 实例直接实现。输出为 GitHub issue，`/ship` 会自动关闭。

### Plan 阶段

**`/plan-ceo-review`** —— "Brian Chesky 模式"。核心问题：这个产品到底是干什么的？目标是找到隐藏在请求中的 10 星产品。四个模式：

| 模式 | 行为 |
|------|------|
| SCOPE EXPANSION | AI 提出宏大版本，每个扩展作为独立决策让你选择 |
| SELECTIVE EXPANSION | 保持当前范围，AI 逐个展示扩展机会 |
| HOLD SCOPE | 现有计划上最大严谨性，不展示任何扩展 |
| SCOPE REDUCTION | 找到最低可行版本，切掉一切非必要功能 |

真实例子：用户说"让卖家上传照片"——AI 不是加文件选择器，而是问：能否自动识别产品？搜索 web 自动生成标题？检测照片质量？这才是真实的产品。

**`/plan-eng-review`** —— 不是"让想法变小"，而是"让想法可构建"。核心产出：架构图。LLM 被迫画图时输出完整得多——序列图、状态图、组件图、数据流图、测试矩阵。强制暴露隐藏假设。

**`/plan-design-review`** —— 每个设计维度 0-10 评分，解释 10 分什么样。AI Slop 检测。交互式——每个设计选择通过 AskUserQuestion 确认用户。

**`/plan-devex-review`** —— 20-45 道强制性问题，三种模式：DX EXPANSION（扩展）、DX POLISH（打磨）、DX TRIAGE（分诊）。基准对比竞品 TTHW（Time to Hello World）。

**`/autoplan`** —— 审查自动驾驶。CEO → Design → Eng → DX 四条管线，六条编码决策原则自动解决大部分问题。仅品味决策呈现给用户。

### Build 阶段

**`/design-consultation`** —— 从零搭建完整设计系统。研究竞品生态，提出创造性风险，生成真实产品 mockup。输出 `DESIGN.md`。

**`/design-shotgun`** —— "给我看看选项。" 生成 4-6 个 AI mockup 变体，浏览器中开对比面板，收集反馈后迭代。Taste memory 学习偏好。

**`/design-html`** —— mockup → 生产级 HTML/CSS。Pretext 计算排版（文本真实 reflow、高度适应内容）。30KB 零依赖。自动检测 React/Svelte/Vue。

### Review 阶段

**`/review`** —— Staff Engineer 级别审查。找 CI 漏掉但会在生产爆发的 bug。auto-fix 明显的，标记完整性缺口。Greptile 感知：自动分类 PR 评论为有效/已修复/误报。

**`/codex`** —— OpenAI Codex CLI 独立第二意见：

| 模式 | 行为 |
|------|------|
| Review | 审查 diff，P1/P2/P3 分类，PASS/FAIL verdict |
| Challenge | 对抗模式——试图破坏你的代码，xhigh 推理 |
| Consult | 开放式对话，session 连续 |

当 `/review`（Claude）和 `/codex`（OpenAI）都审查过同一分支，输出跨模型对比。

**`/cso`** —— 首席安全官。OWASP Top 10 + STRIDE。17 个误报排除，8/10 置信度门禁。

### Test 阶段

**`/qa`** —— 真实浏览器测试 → atomic commit 修 bug → 重新验证 → 回归测试。使用 `$B snapshot -i` 获取交互引用，`$B fill @e3 "value"` 填写，`$B snapshot -D` 验证变更。

**`/qa-only`** —— 纯报告模式，不修改代码。

**`/design-review`** —— 80 项设计审计然后修复。原子提交，before/after 截图。

### Ship 阶段

**`/ship`** —— 同步 main → 测试 → 覆盖率审计 → 推送 → 开 PR。无测试框架则自动搭建。自动调用 `/document-release`。

**`/land-and-deploy`** —— 从"已批准"到"生产已验证"一条命令。

**`/canary`** —— 部署后监控：console 错误、性能回退、页面故障。

### Reflect 阶段

**`/retro`** —— 团队感知周回顾。每人贡献分解、shipping streak、测试健康趋势。

**`/document-release`** —— 交叉对比 diff，更新所有过时文档。Diataxis 四象限覆盖图。

**`/document-generate`** —— 从零生成缺失文档，先读代码再写。

**`/learn`** —— 跨 session 记忆。模式/陷阱/偏好/决策累积到 `learnings.jsonl`。每项有置信度、来源、关联文件。搜索、修剪、导出。其他 skill 自动搜索，推荐时显示"Prior learning applied"。

## Browser Architecture

### Why Bun

选择 Bun 而非 Node.js 的三个原因：

1. **编译二进制** —— `bun build --compile` 生成 ~58MB 独立可执行文件。运行时无需 node_modules。
2. **原生 SQLite** —— Cookie 解密直接读 Chromium 的 SQLite 数据库。`new Database()` 内置，无需 `better-sqlite3`。
3. **原生 TypeScript** —— 服务端直接用 `bun run server.ts`。

瓶颈始终是 Chromium，不是 CLI 或服务端。

### Daemon Model

持久化 Chromium daemon，CLI 通过 localhost HTTP 通信。第一次调用 ~3s，之后 ~100-200ms。

```
Claude Code                     gstack
─────────                      ──────
  Tool call: $B snapshot -i    │  CLI (compiled binary)
  ─────────────────────────→   │  POST /command
                               │  to localhost:PORT
                               └──────────┬───────────┘
                                          │ HTTP
                               ┌──────────▼───────────┐
                               │  Server (Bun.serve)   │
                               │  dispatches command   │
                               └──────────┬───────────┘
                                          │ CDP
                               ┌──────────▼───────────┐
                               │  Chromium (headless)  │
                               │  persistent tabs      │
                               │  cookies carry over   │
                               │  30min idle timeout   │
                               └───────────────────────┘
```

核心优势：浏览器状态持久化——登录一次，cookies、localStorage、tabs 跨命令保持。

### Security Model

- **Localhost only** —— HTTP 服务绑定 127.0.0.1，不可网络访问
- **Bearer token auth** —— 每次启动生成随机 UUID token，state file mode 0o600
- **Dual-listener tunnel** —— `/pair-agent` 时启动第二个 HTTP listener 通过 ngrok 暴露，仅提供锁定后的命令 allowlist。物理端口隔离确保隧道访问者无法触及 `/health`、`/cookie-picker` 等敏感端点
- **Cookie security** —— Keychain 访问需用户批准；解密在内存中完成；数据库只读访问；cookie 值永不进入日志

### Snapshot System

`$B snapshot` 输出带 @ref 的可达性树：

```
  @e1 [heading] "Welcome" [level=1]
  @e2 [textbox] "Email"
  @e3 [button] "Submit"
```

关键 flag：
- `-i` —— 仅交互元素（按钮、链接、输入框）。自动启用 `-C`
- `-a` —— 带红色覆盖框和 ref 标签的标注截图
- `-D` —— 与前一次快照的 unified diff
- `-C` —— 光标交互元素（pointer/onclick 的 div）—— 找到可访问性树遗漏的点击元素
- `-s <css>` —— 限定到 CSS selector 子树

### Productivity Loop: `/scrape` + `/skillify`

1. `/scrape <intent>` —— 原型：agent 手动用 `$B` 命令驱动页面
2. `/skillify` —— 自动合成 Playwright 脚本 + 测试 + fixture
3. `/scrape <intent>` 第二次起仅 ~200ms，通过编码后的 browser-skill 运行

## Power Tools

### Safety Guardrails

| 工具 | 功能 |
|------|------|
| `/careful` | 危险命令前警告（rm -rf、DROP TABLE、force-push） |
| `/freeze <dir>` | 文件编辑限制到单一目录。`/investigate` 自动激活 |
| `/guard` | 完整安全模式 = /careful + /freeze |
| `/unfreeze` | 移除 freeze 边界 |

### Diagrams & PDF

**`/diagram`** —— 英文 → 可编辑图表。Mermaid source + 可编辑 `.excalidraw`（手绘风格） + 渲染 SVG/PNG。完全离线。

**`/make-pdf`** —— Markdown → 出版级 PDF。Mermaid/excalidraw 栅栏渲染为矢量图。支持 `--to html|docx`。

### Context Persistence

**`/context-save`** —— 保存工作上下文（git state、决策、剩余工作）。
**`/context-restore`** —— 从保存的上文中恢复，支持 Conductor workspace 间接力。

### Browse Daemon

**`/setup-browser-cookies`** —— 从 Chrome/Arc/Brave/Edge 解密 cookies 导入 Playwright session。

**`/open-gstack-browser`** —— 带侧边栏扩展和反机器人隐身措施的 GStack Browser。侧边栏是 Claude 实例，Sonnet 导航、Opus 分析。内置六层 prompt injection 防御（ML classifier + Haiku 检查 + canary token + 两层 verdict 投票）。盾牌图标实时状态：green/amber/red。

**Browser Handoff** —— `$B handoff` 打开可见 Chrome 让用户操作（CAPTCHA、MFA），完成后 `$B resume` 自动恢复。三次失败后自动建议。

## OpenClaw Integration

四个 OpenClaw Native Skills：

| Skill | 功能 |
|-------|------|
| `gstack-openclaw-office-hours` | 6 道强制性问题产品评审 |
| `gstack-openclaw-ceo-review` | 4 种模式战略挑战 |
| `gstack-openclaw-investigate` | 根因调试方法论 |
| `gstack-openclaw-retro` | 周工程回顾 |

## iOS QA System

直接通过 USB CoreDevice IPv6 tunnel 驱动真实设备。应用内嵌 `StateServer`（只绑定 loopback）。

**`/ios-qa`** —— 读 Swift 源码，找 `@Observable` + `@Snapshotable`，代码生成 accessors，部署 debug bridge，find→fix→verify 循环。

**`/ios-fix`** —— Iron Law：没有 reproducing snapshot 就不修。

**`/ios-design-review`** —— 真机截图每个屏幕。10 维度评分，低于 7 的通过 AskUserQuestion 呈现。

能力分层：observe（截图/读状态）→ interact（点击/滑动/输入）→ mutate（写状态）→ restore（全恢复）。

## Multi-AI Coordination

### `/pair-agent` —— 跨 Agent 浏览器共享

Agent A（Claude Code）在 GStack Browser 中。Agent B（Codex、OpenClaw、Hermes 等）通过 ngrok tunnel 连接——各自独立标签页。

Dual-listener 架构：本地 listener（完整命令 + root token）只绑定 127.0.0.1；tunnel listener（锁定 26 个命令 allowlist + scoped token only）。

### `/codex` —— 跨模型审查

```
Cross-model analysis:
OVERLAP:          Race condition in payment handler
UNIQUE TO CODEX:  Token comparison timing attack
UNIQUE TO CLAUDE: N+1 query in listing photos
```

## GBrain

`/setup-gbrain` 一键搭建 Agent 持久化知识库。四个路径：Supabase 现有/自建、PGLite 本地（30 秒）、远程 MCP server。

每 repo 信任策略：read-write / read-only / deny。

`/sync-gbrain`：代码索引入 gbrain（增量默认）。写入 CLAUDE.md 搜索引导。

## Installation

### 30 秒

```
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup
```

### Team Mode

```
(cd ~/.claude/skills/gstack && ./setup --team) && gstack-team-init required
```

### 多 Agent

`./setup --host codex|cursor|opencode|factory|slate|kiro|hermes|gbrain`

### Voice Triggers

gstack 支持语音友好触发。不说 `/qa` 而说"测试这个网站"——自动激活。

## See Also

- [Building Effective Agents](building-effective-agents.md) — gstack 是其原则的具体工具实现，每个 skill 对应一个 agent pattern
- [12-Factor Agents](twelve-factor-agents.md) — gstack 实现了其中多项 Factor（错误压缩、3-10 步控制、结构化角色）
- [LLM Wiki](../knowledge-management/llm-wiki.md) — gstack 的 `/learn` 和 GBrain 是给 Agent 的知识管理；LLM Wiki 是给人的
- [Applied LLMs](../llm-engineering/applied-llms.md) — gstack 的评估驱动开发体现了 applied LLMs 思想
- [Codex-maxxing](codex-maxxing.md) — 类似的持久化上下文管理理念
- [OpenAI acquires Ona](openai-acquires-ona.md) — 为 Agent 提供持久化运行环境的基础设施
- [Skills vs Agent](skills-vs-agent.md) — gstack 的结构化角色设计是对 skills-vs-agent 争议的实践回答
