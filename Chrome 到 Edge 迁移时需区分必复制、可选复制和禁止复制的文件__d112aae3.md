---
title: "Chrome 到 Edge 迁移时需区分必复制、可选复制和禁止复制的文件"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]"
source_range: "lines 301-546"
tags:
  - ai-chat
  - chrome
  - edge
  - data-migration
  - profile-files
---

# Chrome 到 Edge 迁移时需区分必复制、可选复制和禁止复制的文件

必复制：Bookmarks、Cookies、History、Login Data、Favicons、Top Sites、Visited Links、Shortcuts、Extensions、Local Extension Settings。可选复制：Custom Dictionary.txt、Preferences（有风险可能冲突）。禁止复制：Preferences、Secure Preferences、Local State，直接覆盖会冲掉 Edge 自身配置。

- 依据：Claude 提供了详细的文件分类表格，区分了必复制、可选和不要复制的文件及原因。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]
