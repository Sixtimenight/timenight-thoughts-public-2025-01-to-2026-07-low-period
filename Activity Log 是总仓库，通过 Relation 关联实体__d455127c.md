---
title: "Activity Log 是总仓库，通过 Relation 关联实体"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - notion-crm
  - activity-log
  - relation
---

# Activity Log 是总仓库，通过 Relation 关联实体

不要为每个 KOL 或 Client 单独建聊天记录库，而是用一个 Activity Log 存放所有活动记录，通过 Relation 字段关联到 KOL Database 和 Client Database。在实体页面中通过筛选 `Related Entity = 当前实体` 自动展示该实体的专属活动流。

- 依据：对话中 ChatGPT 解释了 Activity Log 与 KOL/Client Database 通过 Relation 关联的设计，以及在实体页面自动筛选显示对应记录的原理。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]
