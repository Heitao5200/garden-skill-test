# Video Outline

> **主题**：`待定`（Checkpoint Plan 选择）—— 技术解释类，适合用文件结构、触发链路、对比关系做视觉演示
> **总时长**：约 3 分 18 秒（口播约 792 字 ÷ 4 字/秒）
> **章节数**：5 章 / 31 步

---

## 1. hook-question — 一个 Markdown 文件为什么会改变 Claude？（5 steps · ~33s）

**信息池**（chapter agent 按需挂角标 / 副标 / pull-quote / mono cue）：
- 系列定位：「Claude Code Skills 完全指南」系列第一篇，共 9 篇 —— 来源 article §开头 / L0
- 用户场景：终端输入 `/frontend-design` 后，Claude 输出发生变化 —— 来源 article §写在前面 / L4
- 核心问题：一个 Markdown 文件如何改变 AI 模型行为 —— 来源 article §写在前面 / L7-L9
- 风险提示：不理解它，后面的 Description 设计、模式选择、编排架构都是沙上建楼 —— 来源 article §写在前面 / L9

**开发计划**：

- step 1 (~5s) — hero 问题：为什么 Markdown 能改变 Claude Code 的表现
- step 2 (~6s) — 终端命令 `/frontend-design` 与输出变化形成对照
- step 3 (~6s) — 三个排查疑问：为什么变、没生效查哪、装太多会怎样
- step 4 (~7s) — 所有问题汇聚成一个核心命题
- step 5 (~9s) — 系列第一篇定位：先打地基，再讲后续 8 篇

口播节选：
> 你有没有想过，为什么一个 Markdown 文件，能改变 Claude Code 的表现？
> 这些问题，最后都会回到一个点。

---

## 2. not-plugin — Skill 不是插件（6 steps · ~40s）

**信息池**（chapter agent 按需挂角标 / 副标 / pull-quote / mono cue）：
- 明确否定：Skill 不是插件，不是独立运行程序 —— 来源 article §一 / L12-L16
- 类比：不能通过念说明书让人突然会弹钢琴 —— 来源 article §一 / L14
- 精确定义：结构化 Markdown 文档，教 Claude Code 执行特定业务操作 —— 来源 article §一 / L16
- 运行链路：用户表达任务 → Claude 识别意图 → 加载 Skill → 按多步骤工作流执行 —— 来源 article §一 / L16

**开发计划**：

- step 1 (~6s) — 章节转折：理解 Skill 前先拆掉误会
- step 2 (~6s) — 大字否定：Skill 不是插件，也不是独立程序
- step 3 (~7s) — 钢琴说明书类比：说明文档不会凭空新增能力
- step 4 (~5s) — Skill 更像写给 Claude Code 的操作手册
- step 5 (~9s) — 任务到执行的四段链路：意图、加载、步骤、完成
- step 6 (~7s) — 精确定义落版：结构化文档，不是神秘插件

口播节选：
> Skill 不是插件。
> 它更像一份操作手册。

---

## 3. prompt-but-structured — 它就是提示词，但被工程化了（5 steps · ~35s）

**信息池**（chapter agent 按需挂角标 / 副标 / pull-quote / mono cue）：
- 直白定义：Skills 就是文字提示词，经过精心组织的文字提示词 —— 来源 article §一 / L17
- 设计重点：平平无奇中藏着设计智慧 —— 来源 article §一 / L18
- 结构化能力：目录、入口、参考资料、示例、脚本共同组成工作流 —— 来源 article §一 / L19-L32
- 关键转折：普通文字因为被组织成可加载工作流，才产生显著行为改变 —— 来源 article §一 / L17-L18

**开发计划**：

- step 1 (~7s) — hero 结论：Skills 就是文字提示词
- step 2 (~7s) — 对比：随手提示词 vs 工程化提示词
- step 3 (~7s) — 目录、入口、参考、示例、脚本五个标签组成系统
- step 4 (~6s) — “听起来普通”的反差停顿
- step 5 (~8s) — 普通之处正是系统设计的关键

口播节选：
> 说得直一点，Skills 就是文字提示词。
> 但不是随手写的提示词。

---

## 4. physical-shape — 一个 Skill 文件夹长什么样（8 steps · ~52s）

**信息池**（chapter agent 按需挂角标 / 副标 / pull-quote / mono cue）：
- 必需入口：每个 Skill 是一个包含 `SKILL.md` 的目录 —— 来源 article §一 / L20-L24
- 可选支持文件：模板、示例输出、可执行脚本、详细参考档 —— 来源 article §一 / L20-L32
- 典型目录：`templates/`、`references/`、`examples/`、`scripts/` —— 来源 article §一 / L23-L32
- 最简事实：没有 API 注册、没有编译步骤、没有运行时、没有依赖管理 —— 来源 article §一 / L51-L52

**开发计划**：

- step 1 (~8s) — 三个“没有”：没有 API 注册、没有编译、没有运行时
- step 2 (~5s) — 一个文件夹 + 一个 `SKILL.md` 成为核心形态
- step 3 (~6s) — `templates` 作为可填充模板区域
- step 4 (~6s) — `references` 作为长资料区域
- step 5 (~5s) — `examples` 作为预期输出样例区域
- step 6 (~5s) — `scripts` 作为 Claude 可执行脚本区域
- step 7 (~8s) — 典型目录树完整呈现
- step 8 (~9s) — 结论：放在正确位置，就是完整 Skill

口播节选：
> 一个 Skill 最核心的形态，就是一个文件夹。
> 里面必须有一个 `SKILL.md`。

---

## 5. skill-md — SKILL.md 真正起作用的两块（7 steps · ~38s）

**信息池**（chapter agent 按需挂角标 / 副标 / pull-quote / mono cue）：
- 文件组成：`SKILL.md` 由 YAML frontmatter 和 Markdown 正文组成 —— 来源 article §一 / L33
- `name` 字段：成为 slash-command，例 `/explain-code` —— 来源 article §一 / L37-L51
- `description` 字段：帮助 Claude 决定何时自动加载 Skill —— 来源 article §一 / L39-L51
- 正文示例：解释代码时先类比、画图、逐步走读、提示坑点 —— 来源 article §一 / L45-L50

**开发计划**：

- step 1 (~7s) — `SKILL.md` 分成 YAML 和 Markdown 正文两块
- step 2 (~5s) — `name` 字段变成 slash command
- step 3 (~6s) — `/explain-code` 作为手动触发示例
- step 4 (~6s) — `description` 负责告诉 Claude 何时加载
- step 5 (~6s) — 正文写真正要遵守的流程
- step 6 (~4s) — 示例流程：类比、画图、走读、提醒坑
- step 7 (~4s) — 悬念收束：简单结构为什么改变行为，下一篇拆触发机制

口播节选：
> 真正决定它什么时候被用上的，是 `SKILL.md` 开头那段 YAML。
> 正文部分，就写 Claude 真正要遵守的流程。

---

## 素材清单

### 1. hook-question
- ⚠️ 终端输入 `/frontend-design` 的录屏或模拟终端画面（可用 placeholder）
- ⚠️ Claude 输出前后对比画面（可用 placeholder）
- ✓ Markdown 文件符号、问题节点、系列 9 篇结构可用 CSS/SVG 绘制

### 2. not-plugin
- ✓ “插件 / 程序 / 能力”三类误解可用 CSS/SVG 标签绘制
- ✓ 钢琴说明书类比可用简单线框插图或文字物件绘制
- ✓ 意图识别到工作流执行链路可用节点连线绘制

### 3. prompt-but-structured
- ✓ 随手提示词 vs 工程化提示词对比可用双栏视觉绘制
- ✓ 目录、入口、参考、示例、脚本五元素可用模块图绘制
- ⚠️ 如需真实 Skill 示例截图，可后续提供；否则使用 placeholder

### 4. physical-shape
- ✓ `my-skill/` 目录树可用代码面板绘制
- ✓ `SKILL.md`、`templates/`、`references/`、`examples/`、`scripts/` 可用文件树节点绘制
- ⚠️ 可选真实本地 Skill 目录截图；没有则用模拟目录树

### 5. skill-md
- ✓ YAML frontmatter 和 Markdown body 可用分层代码卡绘制
- ✓ `/explain-code` slash command 可用终端输入条绘制
- ✓ “类比 → 图示 → 走读 → 坑点”流程可用四段卡片绘制
