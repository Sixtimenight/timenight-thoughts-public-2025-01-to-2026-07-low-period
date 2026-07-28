---
title: "廉价VPS的共享IP会导致Claude封禁"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/RackNerd VPS被Claude封禁的解决方案__51f76b71-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/RackNerd VPS被Claude封禁的解决方案__51f76b71-b|RackNerd VPS被Claude封禁的解决方案__51f76b71-b]]"
source_range: "lines 1-66"
tags:
  - ai-chat
  - needs-verification
---

# 廉价VPS的共享IP会导致Claude封禁

RackNerd这类廉价VPS存在多用户共用出口IP的问题，Anthropic会封锁整个数据中心ASN，导致无辜用户被连带封禁。

- 依据：Claude确认廉价VPS普遍存在IP共享问题，封锁的是ASN而非个人用户
- 来源：[[10-思考/AI对话归档/10-对话/Claude/RackNerd VPS被Claude封禁的解决方案__51f76b71-b|RackNerd VPS被Claude封禁的解决方案__51f76b71-b]]
