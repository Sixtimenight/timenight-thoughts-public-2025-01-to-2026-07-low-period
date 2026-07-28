---
title: "Codex 的 wire_api 只接受 \"responses\" 这一个合法值"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - codex
  - config
---

# Codex 的 wire_api 只接受 "responses" 这一个合法值

Codex Desktop App 的 config.toml 中 `wire_api` 字段只认 `"responses"`，写成 `"chat_completions"`、`"chat"` 等其他值都会触发 "unknown variant" 验证错误。修改为 `"responses"` 后保存重启即可消除该格式错误。

- 依据：Claude 18 指出 wire_api 必须为 "responses"
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
