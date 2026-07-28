---
title: "通过用户反馈迭代简化 Prompt"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Prompt 工程和系统提示词设计__bbfde9d1-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Prompt 工程和系统提示词设计__bbfde9d1-8|Prompt 工程和系统提示词设计__bbfde9d1-8]]"
source_range: "lines 1-146"
tags:
  - ai-chat
  - prompt-engineering
---

# 通过用户反馈迭代简化 Prompt

当用户对 AI 生成的初始 Prompt 模板提出具体否定（如去除无关的排版建议）时，应立即剥离冗余约束，仅保留核心的语言风格和结构要求，以提升输出的适用性。

- 依据：用户指出竖排排版不适用后，Claude 将 Prompt 从包含排版细节简化为纯语言风格约束。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Prompt 工程和系统提示词设计__bbfde9d1-8|Prompt 工程和系统提示词设计__bbfde9d1-8]]
