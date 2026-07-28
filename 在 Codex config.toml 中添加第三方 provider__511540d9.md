---
title: "在 Codex config.toml 中添加第三方 provider"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - codex-config
  - third-party-api
---

# 在 Codex config.toml 中添加第三方 provider

在 `[model_providers]` 段落下追加新的 provider 配置块，使用 `wire_api = "responses"` 以匹配 Codex 的新格式。示例：`[model_providers.my99ai]` 下设置 `name`、`base_url`、`wire_api` 和 `env_key`。如需切换默认 provider，修改顶层 `model_provider` 的值即可。

- 依据：用户配置文件中已有 [model_providers.codex] 段指向 5ai2.com，Claude 10 指导追加 [model_providers.my99ai] 段并切换 model_provider 值
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
