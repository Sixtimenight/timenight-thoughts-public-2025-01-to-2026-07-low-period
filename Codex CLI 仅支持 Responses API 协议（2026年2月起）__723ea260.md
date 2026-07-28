---
title: "Codex CLI 仅支持 Responses API 协议（2026年2月起）"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - codex
  - responses-api
  - protocol-compatibility
---

# Codex CLI 仅支持 Responses API 协议（2026年2月起）

自 2026 年 2 月起，Codex CLI 完全移除了 Chat Completions 支持，`wire_api` 字段只接受 `"responses"`。这意味着 DeepSeek、Kimi、GLM、Qwen 等只提供 Chat Completions 端点的第三方模型，无法直接通过配置 base_url 接入 Codex CLI，因为协议层不兼容。若必须使用这类模型，需要本地代理（如 codeproxy-ai/cli）在中间做协议转换，将 Responses API 请求转为 Chat Completions 格式再转发。

- 依据：Claude 明确指出 2026年2月起 Codex CLI 完全移除 Chat Completions 支持，wire_api 仅接受 responses；多份搜索结果也确认此点
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
