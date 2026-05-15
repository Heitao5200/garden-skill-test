这是「Claude Code Skills 完全指南」系列的第一篇。本系列共 9篇，构成一套完整的知识体系。

---
写在前面
你大概率已经听说了 Claude Code Skills。也许你已经安装了几个。也许你在终端里输入 /frontend-design，看到 Claude 的输出确实变了，感到了一丝惊喜。
然后呢？
你不知道它为什么变了。你不知道它是怎么变的。你不知道如果它没有生效，该从哪里排查。你甚至不确定——那些你安装但从没用过的 Skills，是不是正在拖慢 Claude 的表现。
这些问题的答案，都藏在一个最基础的问题里：
一个 Markdown 文件，到底是如何改变一个 AI 模型的行为的？
理解这件事，是你构建、选择、调试所有 Skill 的起点。不理解它，后面的一切——Description 设计、模式选择、编排架构——都是在沙子上盖楼。

---
一、Skill 到底是什么？—— 最精确的定义
先清除一些常见的误解。
Skill 不是插件。它不是一段可以独立运行的程序。它不会给 Claude 添加新的"能力"，就像你不能通过给一个人念一段说明书让他突然会弹钢琴一样。
那它是什么？
Skill 本质上是结构化文档——Markdown 文件——教会 Claude Code 如何执行特定的业务操作。当你说出一句话，Claude 识别意图，加载对应的 Skill，然后按照其中的多步骤工作流来完成任务。
用一位技术分析者的话说得更直白：Skills 就是文字提示词。经过精心组织的文字提示词——但本质上还是文字提示词。
这听起来似乎平平无奇。但恰恰是这种"平平无奇"中藏着深刻的设计智慧。要理解这一点，我们需要先搞清楚 Skill 的物理结构。
一个 Skill 的完整形态
每个 Skill 是一个包含 SKILL.md 作为入口点的目录。它可以包含可选的支持文件——供 Claude 填充的模板、展示预期格式的示例输出、Claude 可以执行的脚本，或详细的参考档。
一个典型的 Skill 目录长这样：
text
my-skill/
├── SKILL.md           # 主指令文件（必需）
├── templates/         # 模板文件
│   └── report.md
├── references/        # 参考资料
│   └── style-guide.md
├── examples/          # 示例输出
│   └── sample.md
└── scripts/           # 可执行脚本
    └── validate.sh
而 SKILL.md 自身由两部分组成：YAML frontmatter（在 --- 标记之间），告诉 Claude 什么时候使用该 Skill；以及 Markdown 正文，提供 Claude 在 Skill 被调用时遵循的指令。
一个最简示例：
YAML

---
name: explain-code
description: Explains code with visual diagrams and analogies.
  Use when explaining how code works, teaching about a codebase,
  or when the user asks "how does this work?"

---
Markdown
When explaining code, always include:

1. Start with an analogy: Compare the code to something from everyday life
2. Draw a diagram: Use ASCII art to show the flow
3. Walk through the code: Explain step-by-step what happens
4. Highlight a gotcha: What's a common mistake or misconception?
name 字段成为 /slash-command（输入 /explain-code 即可手动触发），description 帮助 Claude 决定何时自动加载它。
就是这样。没有 API 注册，没有编译步骤，没有运行时，没有依赖管理。一个文件夹，一个 Markdown 文件，放在正确的位置，就是一个完整的 Skill。
这引出了本文最核心的问题：如此简单的结构，凭什么能产生如此显著的行为改变？
