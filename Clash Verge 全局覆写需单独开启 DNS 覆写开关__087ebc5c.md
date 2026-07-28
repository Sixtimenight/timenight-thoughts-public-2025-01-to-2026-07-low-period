---
title: "Clash Verge 全局覆写需单独开启 DNS 覆写开关"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]"
source_range: "lines 301-457"
tags:
  - ai-chat
  - clash-verge
  - dns-override
  - troubleshooting
---

# Clash Verge 全局覆写需单独开启 DNS 覆写开关

在 Clash Verge 设置页面的「覆写」或「Override」区域，全局覆写可能有一个独立的 DNS 覆写开关。如果该开关关闭，即使在全局覆写里配置了 `dns: fake-ip-filter` 等规则也不会生效。排查时先确认该开关已打开。

- 依据：对话中 Claude 18 发现「DNS 覆写是关着的」，打开后全局覆写的 dns 配置才能生效。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]
