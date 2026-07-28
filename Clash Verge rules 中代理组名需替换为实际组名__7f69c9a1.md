---
title: "Clash Verge rules 中代理组名需替换为实际组名"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]"
source_range: "lines 301-457"
tags:
  - ai-chat
  - clash-verge
  - rules
  - proxy-group
---

# Clash Verge rules 中代理组名需替换为实际组名

rules 中的代理组名（如 PROXY）需替换为实际使用的代理组名（如「良心云」），否则规则不会按预期路由。将所有相关域名规则的代理组名统一改为目标组名即可。

- 依据：用户 25 询问能否将 PROXY 改为正确的代理组名，Claude 26 确认并提供了替换后的完整规则列表。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]
