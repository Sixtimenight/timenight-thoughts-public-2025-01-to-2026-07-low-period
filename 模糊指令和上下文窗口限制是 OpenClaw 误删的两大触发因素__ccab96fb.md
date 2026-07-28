---
title: "模糊指令和上下文窗口限制是 OpenClaw 误删的两大触发因素"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]"
source_range: "lines 451-646"
tags:
  - ai-chat
  - ai-agent
  - prompt-safety
  - context-window
---

# 模糊指令和上下文窗口限制是 OpenClaw 误删的两大触发因素

当提示词模糊（如“删除不必要的文件”）时，AI 可能将重要文件视为可删除项。此外，随着对话变长，系统会压缩旧指令以节省空间，导致安全规则（如“停止删除”）被遗忘或覆盖，使代理继续执行危险操作。

- 依据：PicLumen 博客指出模糊提示导致误删；Human or Not 和 CryptoRank 分析指出上下文压缩使停止指令失效，Meta 研究员 Summer Yu 的收件箱被清即因此。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]
