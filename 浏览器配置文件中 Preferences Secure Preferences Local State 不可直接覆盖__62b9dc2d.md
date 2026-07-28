---
title: "浏览器配置文件中 Preferences/Secure Preferences/Local State 不可直接覆盖"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]"
source_range: "lines 301-546"
tags:
  - ai-chat
  - edge
  - chrome
  - config-files
  - risk-warning
---

# 浏览器配置文件中 Preferences/Secure Preferences/Local State 不可直接覆盖

Edge 的 `Preferences`、`Secure Preferences`、`Local State` 三个文件记录了扩展信息和核心配置。直接从 Chrome 覆盖这些文件会冲掉 Edge 自身的配置，导致设置丢失或冲突。迁移时应跳过这些文件，扩展信息通过 Extensions 文件夹单独处理。

- 依据：Claude 多次强调直接覆盖 Preferences、Secure Preferences、Local State 的风险，建议跳过。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]
