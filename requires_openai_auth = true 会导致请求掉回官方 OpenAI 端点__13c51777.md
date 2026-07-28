---
title: "requires_openai_auth = true 会导致请求掉回官方 OpenAI 端点"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 1201-1500"
tags:
  - ai-chat
  - codex
  - troubleshooting
---

# requires_openai_auth = true 会导致请求掉回官方 OpenAI 端点

当 config.toml 中设置 `requires_openai_auth = true` 时，Codex 会忽略 provider 的 key 配置，改用 auth.json 里的官方 OpenAI 认证令牌去请求 `api.openai.com`。如果此时 auth.json 里残留的是官方 key 而非第三方 key，请求就会以第三方 key 去打官方接口，触发 401 Unauthorized。

- 依据：Claude 26 和 28 消息中指出 `requires_openai_auth = true` 的含义是"忽略 provider 的 key 配置，改用官方认证令牌"，这正是 401 报错的根本原因。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
