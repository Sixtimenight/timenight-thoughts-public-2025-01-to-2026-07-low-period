---
title: "Codex 双层架构：Auth 层与 Model 层解耦"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 1501-1800"
tags:
  - ai-chat
  - codex
  - architecture
  - third-party-api
---

# Codex 双层架构：Auth 层与 Model 层解耦

Codex 内部架构分为两层：Auth 层负责登录状态、Plus 会员验证、插件权限、Mobile 解锁和额度查询，认的是 ChatGPT 账号；Model 层负责实际对话请求，认的是 config.toml 里配置的 provider。这种解耦是实现「保留官方登录 + 走第三方 API」方案的技术基础。

- 依据：untrusted_transcript 中 OpenAI Hub 教程和 cc-switch 文档均提到 Auth 层与 Model 层的分工
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
