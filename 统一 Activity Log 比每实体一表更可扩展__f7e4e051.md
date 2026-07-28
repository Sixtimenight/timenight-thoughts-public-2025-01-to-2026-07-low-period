---
title: "统一 Activity Log 比每实体一表更可扩展"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - notion-crm
  - scalability
---

# 统一 Activity Log 比每实体一表更可扩展

100 个 KOL 如果每人建一个聊天记录库会迅速无法维护；正确做法是一个 Activity Log 存放所有记录（例如 1000 条），通过 Relation + 筛选实现按实体视图划分。这种结构能支撑几千个联系人。

- 依据：对话中以 100 个 KOL 为例，对比了「每人一个表」与「统一 Activity Log」两种做法的可维护性。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]
