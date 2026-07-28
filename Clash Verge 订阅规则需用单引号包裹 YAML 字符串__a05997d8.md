---
title: "Clash Verge 订阅规则需用单引号包裹 YAML 字符串"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]"
source_range: "lines 301-457"
tags:
  - ai-chat
  - clash-verge
  - yaml-syntax
  - rules
---

# Clash Verge 订阅规则需用单引号包裹 YAML 字符串

在 Clash Verge 的 rules 列表中添加域名规则时，每条规则需用单引号包裹，如 `- 'DOMAIN-SUFFIX,moledao.io,良心云'`。直接写不带引号的规则可能导致 YAML 解析错误。规则应放在 rules 列表最前面以确保优先匹配。

- 依据：用户 23 反馈只需加单引号即可，Claude 24 确认了正确的 YAML 格式并指定插入位置。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]
