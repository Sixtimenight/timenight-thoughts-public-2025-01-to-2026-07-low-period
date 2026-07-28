---
title: "LangGraph 负责编排而非直接控制客户端"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 2101-2400"
tags:
  - ai-chat
  - framework
---

# LangGraph 负责编排而非直接控制客户端

LangGraph 管理状态、分支、暂停与恢复，但不直接控制 Claude Code 或 WorkBuddy；需要自行实现适配器将编排指令转换为对具体客户端的调用。

- 依据：文本明确 LangGraph 不能直接控制客户端，需实现 ClaudeCodeAdapter 和 WorkBuddyAdapter
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
