---
title: "特定消息发不出去通常是内容触发spam过滤器而非全局限额"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/X DM Sending Failure Fixes__2fc88f38-c.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/X DM Sending Failure Fixes__2fc88f38-c|X DM Sending Failure Fixes__2fc88f38-c]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - grok
  - x-twitter
  - spam-filter
---

# 特定消息发不出去通常是内容触发spam过滤器而非全局限额

如果只有某一段话发送失败而其他消息正常，大概率是X的spam/反垃圾过滤器针对该消息内容触发了限制，常见于BD推广场景。需要针对性改写内容而非等待限额恢复。

- 依据：Grok 4明确指出这是X的spam过滤器针对特定消息内容触发的限制，不是全局限额或网络问题。
- 来源：[[10-思考/AI对话归档/10-对话/Grok/X DM Sending Failure Fixes__2fc88f38-c|X DM Sending Failure Fixes__2fc88f38-c]]
