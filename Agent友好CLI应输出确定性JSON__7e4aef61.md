---
title: "Agent友好CLI应输出确定性JSON"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 751-1050"
tags:
  - ai-chat
  - cli-design
  - json-protocol
---

# Agent友好CLI应输出确定性JSON

Codex适合调用返回确定性JSON的CLI，OpenAI官方也建议为Codex设计可组合、输出可预测JSON的Agent友好CLI。JSON应包含agent标识、状态、会话上下文、响应内容和耗时等字段，使调用方无需理解被调用方的屏幕布局。

- 依据：Codex非常适合调用这种返回确定性JSON的CLI；OpenAI官方也建议为Codex设计可组合、输出可预测JSON的Agent友好CLI。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
