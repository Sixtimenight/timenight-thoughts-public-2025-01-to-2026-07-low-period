---
title: "Claude Code 会话数据保留条件与恢复路径"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 1051-1350"
tags:
  - ai-chat
  - claude-code
  - session-persistence
---

# Claude Code 会话数据保留条件与恢复路径

Claude Code 在正常项目模式下运行时会自动保存会话数据（除非显式使用 --no-save 参数）。即使通过第三方 API 代理调用，只要没有禁用保存，本地仍会有会话记录。用户找不到的原因通常是不知道本地存储路径，而非数据丢失。

- 依据：ChatGPT 指出当时运行 Claude Code 时没有加 --no-save 参数，因此 Claude Code 认为是正常项目并保存了会话，只是用户不知道怎么看。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
