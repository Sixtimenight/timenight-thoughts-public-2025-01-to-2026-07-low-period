---
title: "管道阶段应使用状态字段而非独立数据库"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - notion
  - data-architecture
---

# 管道阶段应使用状态字段而非独立数据库

项目的不同阶段（如Lead、Outreach、Won）应作为Status字段存在于同一个数据库中，而不是为每个阶段创建独立的数据库。这能避免同一项目在多处重复录入导致数据混乱。

- 依据：Lead 和 Outreach 不要分 Database。直接做成 Status... 一个项目从头到尾只建一次
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]
