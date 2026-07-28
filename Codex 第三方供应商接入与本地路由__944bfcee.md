---
title: "Codex 第三方供应商接入与本地路由"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 1801-2100"
tags:
  - ai-chat
  - codex
  - routing
  - deepseek
  - cc-switch
---

# Codex 第三方供应商接入与本地路由

Codex 仅支持 Chat Completions 协议的供应商（如 DeepSeek、Kimi、MiniMax、GLM）必须启用本地路由，CC Switch 会将 Codex 的 Responses 请求转换为 Chat Completions 请求。配置步骤：在 CC Switch Codex 标签添加供应商预设 → 启用本地路由 → 启用 Codex 接管 → 重启 Codex。DeepSeek 预设已内置 base URL、模型、thinking 参数，无需手动拼接口路径。

- 依据：codex-deepseek-routing-guide-zh.md 和 codex-official-auth-preservation-guide-zh.md 中的配置指引
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
