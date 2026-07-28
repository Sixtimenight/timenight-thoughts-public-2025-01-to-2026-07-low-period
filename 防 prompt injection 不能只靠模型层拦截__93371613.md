---
title: "防 prompt injection 不能只靠模型层拦截"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Codex 安全性问题__28d4d003ed.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Codex 安全性问题__28d4d003ed|Codex 安全性问题__28d4d003ed]]"
source_range: "lines 1-246"
tags:
  - ai-chat
  - ai-security
  - prompt-injection
  - needs-verification
---

# 防 prompt injection 不能只靠模型层拦截

学界和业界主流判断是：coding agent 必须读取大量不可信文本（代码、注释、文档、issue、网页），又同时拥有工具/执行/网络/凭证权限，因此 prompt injection 是系统架构问题，必须靠最小权限、沙箱、审批、凭证隔离、数据/指令分层来防御。

- 依据：ChatGPT 2 在第 4 节总结中指出，对 agent 来说 prompt injection 是系统架构问题而非模型层可解决的问题。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Codex 安全性问题__28d4d003ed|Codex 安全性问题__28d4d003ed]]
