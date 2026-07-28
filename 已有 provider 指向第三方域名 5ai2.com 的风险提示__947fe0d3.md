---
title: "已有 provider 指向第三方域名 5ai2.com 的风险提示"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - security
  - third-party-relay
---

# 已有 provider 指向第三方域名 5ai2.com 的风险提示

当前 `[model_providers.codex]` 的 base_url 指向非官方域名 5ai2.com，且 requires_openai_auth=true，意味着 ChatGPT 登录态经过第三方中继转发。应确认 Codex 安装包来源是否可信，避免账号安全风险。

- 依据：Claude 10 指出 base_url=https://5ai2.com 与 requires_openai_auth=true 的组合意味着登录会话经非官方服务器转发
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
