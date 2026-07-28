---
title: "多 Agent 联合需要加一层总协调器而非直接 A2A"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 1-150"
tags:
  - ai-chat
  - multi-agent
  - coordinator
---

# 多 Agent 联合需要加一层总协调器而非直接 A2A

将 Claude Code、Codex、WorkBuddy 等多个 Agent 客户端联合使用时，它们不会天然互相调用，需要在之上加一层“总协调器”把各客户端包装成可调用的执行节点。对于本地场景，先做 Agent 控制台比直接上复杂的 A2A 协议更合适。

- 依据：ChatGPT 4 在用户提出联合三个 Agent 的需求时给出的架构建议
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
