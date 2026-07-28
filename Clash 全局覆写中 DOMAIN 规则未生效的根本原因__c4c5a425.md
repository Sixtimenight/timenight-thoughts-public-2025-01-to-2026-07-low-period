---
title: "Clash 全局覆写中 DOMAIN 规则未生效的根本原因"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - clash
  - proxy
  - fake-ip
  - needs-verification
---

# Clash 全局覆写中 DOMAIN 规则未生效的根本原因

在 fake-ip 模式下，DNS 解析返回假 IP，Clash 内核对某些连接走 IP 规则而非域名规则，导致 DOMAIN-SUFFIX 规则未命中，被 GEOIP,CN,DIRECT 抢先匹配。解决方案是在全局覆写中添加 fake-ip-filter，将相关域名列入真实 DNS 解析，使 DOMAIN 规则能正常生效。

- 依据：Claude 12 指出 enhanced-mode: fake-ip 是问题根源，fake-ip 模式下 DOMAIN 规则未命中被 GEOIP 抢先匹配，建议添加 fake-ip-filter
- 来源：[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]
