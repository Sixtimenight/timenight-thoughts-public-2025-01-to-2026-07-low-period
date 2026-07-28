---
title: "不应依赖第三方客户端，应自建 Agent Hub 界面"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 1351-1650"
tags:
  - ai-chat
  - tooling
  - architecture
---

# 不应依赖第三方客户端，应自建 Agent Hub 界面

不要试图让 Claude 客户端显示终端会话或依赖 CC Switch 等第三方实现，而应直接构建自己的 Agent Hub，将 Codex、Claude Code（CC Switch）、WorkBuddy 都作为后端执行器。界面完全自研，底层仍调用 claude -p 等命令。

- 依据：untrusted_transcript 明确指出依赖第三方客户端这条路「未必成立」且受限于第三方实现，建议直接做自己的 Agent Hub。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
