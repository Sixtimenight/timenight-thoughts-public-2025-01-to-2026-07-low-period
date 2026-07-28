---
title: "Codex 双层认证架构：Auth 层与 Model 层可解耦"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 1201-1500"
tags:
  - ai-chat
  - codex
  - architecture
---

# Codex 双层认证架构：Auth 层与 Model 层可解耦

Codex 内部分两层独立运作：Auth 层（auth.json）负责登录状态、Mobile 远程控制、插件权限，认的是 ChatGPT 官方账号；Model 层（config.toml）负责实际对话请求，认的是 provider 配置。这两层可以解耦——让 Auth 层保持官方登录态，Model 层走第三方中转。

- 依据：Claude 30 消息中明确说明 Codex 内部分两层，Auth 层认 ChatGPT 账号，Model 层认 config.toml 的 provider 配置，可以同时满足 Mobile 和第三方 API 需求。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
