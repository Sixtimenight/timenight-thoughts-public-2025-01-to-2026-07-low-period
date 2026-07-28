---
title: "多 Agent 协调器应使用适配器统一事件格式"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 151-450"
tags:
  - ai-chat
  - architecture
  - reusable
---

# 多 Agent 协调器应使用适配器统一事件格式

不同 Agent 客户端输出格式差异很大，应通过 Adapter 模式统一为同一种事件格式。适配器统一返回包含 agent、type、timestamp、content 字段的 JSON 事件，使总协调器无需关心各客户端的原始输出差异。

- 依据：untrusted_transcript 中 Adapter 模式与统一 JSON 事件格式的设计建议
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
