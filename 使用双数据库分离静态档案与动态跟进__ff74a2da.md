---
title: "使用双数据库分离静态档案与动态跟进"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/就是 Notion 呢？__ddfcd5d8a2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/就是 Notion 呢？__ddfcd5d8a2|就是 Notion 呢？__ddfcd5d8a2]]"
source_range: "lines 1-143"
tags:
  - ai-chat
  - notion
  - database-design
---

# 使用双数据库分离静态档案与动态跟进

将线索客户总库（静态）与Outreach跟进日志（动态）拆分为两个独立数据库，通过Relation属性关联，实现数据动静分离，避免单表冗余并提升管理清晰度。

- 依据：第一步：创建两个基础数据库，通过Relation关联实现动静分离
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/就是 Notion 呢？__ddfcd5d8a2|就是 Notion 呢？__ddfcd5d8a2]]
