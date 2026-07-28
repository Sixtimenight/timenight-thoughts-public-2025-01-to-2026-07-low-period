---
title: "config.toml 中哪些段落是自动生成的"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - codex-config
  - troubleshooting
---

# config.toml 中哪些段落是自动生成的

`[marketplaces.*]`、`[plugins.*]`、`[mcp_servers.*]`、`[desktop]`、`[projects.'...']`、`notify` 等段落由 Codex 应用自动管理，用户不应修改。需关注的是顶层全局设置和 `[model_providers.*]` 段落。

- 依据：Claude 10 逐段拆解了用户提供的完整 config.toml，标注了可忽略和需关注的部分
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
