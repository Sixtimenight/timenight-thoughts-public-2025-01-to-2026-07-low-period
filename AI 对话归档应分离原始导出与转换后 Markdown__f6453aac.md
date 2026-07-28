---
title: "AI 对话归档应分离原始导出与转换后 Markdown"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/保存对话到Obsidian__7c721496ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/保存对话到Obsidian__7c721496ef|保存对话到Obsidian__7c721496ef]]"
source_range: "lines 601-835"
tags:
  - ai-chat
  - obsidian
  - data-management
---

# AI 对话归档应分离原始导出与转换后 Markdown

`00-Raw-Exports` 存放官方 ZIP、JSON、HTML 等原始文件，禁止 Obsidian 或脚本覆盖；`10-Conversations` 存放转换后的 Markdown。永久保留原始导出文件，只保留 Markdown 会导致无法回溯。

- 依据：untrusted_transcript 中明确要求 00-Raw-Exports 放官方 ZIP/JSON/HTML，10-Conversations 放转换后 Markdown，并强调不要只保留 Markdown。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/保存对话到Obsidian__7c721496ef|保存对话到Obsidian__7c721496ef]]
