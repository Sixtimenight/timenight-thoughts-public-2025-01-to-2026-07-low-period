---
title: "Clash 规则优先级：prepend-rules 覆盖订阅原有规则"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/微软账号登录问题__9abec510-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/微软账号登录问题__9abec510-f|微软账号登录问题__9abec510-f]]"
source_range: "lines 1-268"
tags:
  - ai-chat
  - clash
  - rule-priority
  - merge-override
---

# Clash 规则优先级：prepend-rules 覆盖订阅原有规则

Clash Verge 的 `prepend-rules` 机制将自定义规则插入到所有规则的最前面优先匹配，因此可以覆盖订阅配置中原本将微软登录域名放行直连的规则。这是解决订阅更新后规则被覆盖问题的推荐做法。

- 依据：对话中 Claude 解释 prepend-rules 的作用是「插到所有规则最前面，优先匹配，不会被订阅原有规则覆盖」
- 来源：[[10-思考/AI对话归档/10-对话/Claude/微软账号登录问题__9abec510-f|微软账号登录问题__9abec510-f]]
