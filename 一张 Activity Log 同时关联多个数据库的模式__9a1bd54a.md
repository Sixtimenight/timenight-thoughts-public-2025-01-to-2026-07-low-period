---
title: "一张 Activity Log 同时关联多个数据库的模式"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]"
source_range: "lines 1201-1500"
tags:
  - ai-chat
  - notion
  - database-design
  - multi-relation
---

# 一张 Activity Log 同时关联多个数据库的模式

可以为 Activity Log 添加多个 Relation 属性，分别关联不同的数据库（如 Client Database 和 KOL Database）。这样一张活动记录表就能同时服务于客户管理和 KOL 管理，通过不同的关系列区分关联对象，部分字段可为空以适配不同场景。

- 依据：对话中 KOL Database 部分展示了 Activity Log 同时包含 Client 和 KOL 两个 Relation 列的表格结构。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]
