---
title: "ChatGPT官方导出包含结构化元数据"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/American Cowpokes Image__7a6b25ec11.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/American Cowpokes Image__7a6b25ec11|American Cowpokes Image__7a6b25ec11]]"
source_range: "lines 1-27"
tags:
  - ai-chat
  - chatgpt-export
  - data-structure
---

# ChatGPT官方导出包含结构化元数据

ChatGPT的官方导出文件包含标准化的元数据字段：source_type（来源类型）、conversation_id（对话唯一标识）、created/updated/exported 时间戳、tags 标签数组，以及 conversation 的 message_count。这些字段可用于对话归档、溯源和批量管理。

- 依据：untrusted_transcript 中的 YAML frontmatter 包含 source_type: official-export, conversation_id, created/updated/exported 时间戳, tags, message_count 等字段
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/American Cowpokes Image__7a6b25ec11|American Cowpokes Image__7a6b25ec11]]
