---
title: "Claude Code 的正确启动与初始化流程"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/请问现在怎么办__2db47027f2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/请问现在怎么办__2db47027f2|请问现在怎么办__2db47027f2]]"
source_range: "lines 1-81"
tags:
  - ai-chat
---

# Claude Code 的正确启动与初始化流程

使用 Claude Code 时，应先通过 `cd` 命令进入项目目录，再输入 `claude` 启动。强烈建议随后执行 `/init` 命令，该命令会创建 `CLAUDE.md` 文件，作为记录项目架构、技术栈和代码规范的“员工手册”，从而提升后续交互的准确性。

- 依据：文本详细描述了 cd -> claude -> /init -> CLAUDE.md 的工作流。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/请问现在怎么办__2db47027f2|请问现在怎么办__2db47027f2]]
