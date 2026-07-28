---
title: "风格迁移 Prompt 需明确语言标记与输出约束"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Prompt 工程和系统提示词设计__bbfde9d1-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Prompt 工程和系统提示词设计__bbfde9d1-8|Prompt 工程和系统提示词设计__bbfde9d1-8]]"
source_range: "lines 1-146"
tags:
  - ai-chat
  - prompt-engineering
  - style-transfer
---

# 风格迁移 Prompt 需明确语言标记与输出约束

设计风格迁移 Prompt 时，必须明确定义目标风格的特定套语（如政治公文用语）、修辞逻辑（如上纲上线）以及输出格式约束（如字数限制），同时排除与核心风格无关的视觉或排版指令。

- 依据：Claude 提供的 Prompt 框架强调使用'严正声明'等套语、200字限制，并去除了竖排格式。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Prompt 工程和系统提示词设计__bbfde9d1-8|Prompt 工程和系统提示词设计__bbfde9d1-8]]
