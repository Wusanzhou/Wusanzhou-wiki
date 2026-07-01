# Obsidian Graph View 命名与链接的实战经验

通过实际操作发现并修复了 LLM Wiki 在 Obsidian 中的三个关键问题。

## 教训 1：不用 `index.md` 做课程主页

**问题**：多个子目录都使用 `index.md` 作为课程主页，Obsidian graph view 只显示文件名不显示路径，导致 8 个节点全叫 "index"，无法区分。

**解决**：用描述性文件名（如 `GPT-3 论文.md`、`Agents 构建指南.md`），graph view 立刻可读。配合 `graph.json` 的 `colorGroups` 按 `path:wiki/` / `path:raw/` 路径着色效果更佳。

**配置方法**：编辑 `.obsidian/graph.json`，在 `colorGroups` 数组中添加 `{"query": "path:raw/", "color": {"a": 1, "rgb": 7184220}}` 等条目。

## 教训 2：Wikilink 默认只匹配 .md，.html 须显式指定

**问题**：所有课件都是 `.html` 文件，但 wikilink 写成 `[[lessons/0001-xxx]]`（无扩展名），Obsidian 默认只查找 `.md`，导致 22 个已存在的课件在 graph view 中显示为"未创建"。

**解决**：所有指向 `.html` 文件的 wikilink 必须显式带扩展名：`[[lessons/0001-xxx.html]]`。

**启示**：LLM Wiki 的 `/teach` 技能生成 `.html` 课件，而 Obsidian 的链接生态以 `.md` 为中心。后续新建课程时，要么在 index 中直接写 `[[lessons/xxx.html]]`（含扩展名），要么考虑课件也做成 `.md` 以简化链接。

## 教训 3：批量操作时文件名中的空格是头号陷阱

**问题**：用 `find ... | xargs` 管道批量 sed 替换时，文件名含空格（如 `"GPT-3 论文.md"`）会导致 xargs 按空格拆分，部分文件被静默跳过。

**解决**：始终使用 `find ... -print0 | xargs -0` 处理含空格文件名。Mac 上 sed 需要 `sed -i ''` 语法。

## 对后续教学的影响

- 新建课程时应直接从描述性文件名开始，避免事后重命名
- 课件 wikilink 模板应包含 `.html` 扩展名
- 所有涉及文件操作的教学习惯都应强调 `-print0 | xargs -0` 模式
- Graph view 着色配置应作为首次搭建 Obsidian vault 的标准步骤
