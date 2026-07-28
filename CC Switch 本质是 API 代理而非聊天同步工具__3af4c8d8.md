---
title: "CC Switch 本质是 API 代理而非聊天同步工具"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 1051-1350"
tags:
  - ai-chat
  - cc-switch
  - api-proxy
---

# CC Switch 本质是 API 代理而非聊天同步工具

CC Switch 只改变 Claude Code 的 API 调用链路（Claude Code → CC Switch → 第三方 API），不会把聊天同步到 Claude Desktop，也不会生成聊天界面。因此试图通过 CC Switch 将对话同步到官方客户端是不可行的。

- 依据：对话中 ChatGPT 明确指出 CC Switch 本质上只是把 API 调用链路做了转接，不会同步到 Claude Desktop。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
