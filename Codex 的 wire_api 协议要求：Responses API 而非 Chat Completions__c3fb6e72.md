---
title: "Codex 的 wire_api 协议要求：Responses API 而非 Chat Completions"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 1501-1800"
tags:
  - ai-chat
  - codex
  - api-protocol
  - responses-api
  - gateway
---

# Codex 的 wire_api 协议要求：Responses API 而非 Chat Completions

Codex 使用的是 OpenAI Responses API（/v1/responses 端点），不是传统的 /v1/chat/completions。第三方平台必须支持 Responses API 才能直接对接；如果上游只支持 Chat Completions 协议，需要使用 CCX 或 CC Switch 这类网关做协议转换。

- 依据：OpenAI Hub 教程强调 Responses API 是 Codex 的新格式；cc-switch 文档和 CodexGuide 也提到不支持 Responses 时需本地路由转换
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
