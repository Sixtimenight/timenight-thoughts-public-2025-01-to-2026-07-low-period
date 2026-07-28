---
title: "推荐 Activity Log 字段结构"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - notion-crm
  - database-schema
---

# 推荐 Activity Log 字段结构

Activity Log 建议包含以下字段：Date（日期）、Related Entity（Relation 关联）、Owner（负责人）、Channel（渠道选择）、Summary（摘要）、Next Action（下一步动作）。其中 Related Entity 是核心，通过它实现与 KOL/Client Database 的双向关联。

- 依据：对话中明确列出了 Activity Log 的推荐字段表及其类型。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Notion BD 表格设置__fa8dfe6daf|Notion BD 表格设置__fa8dfe6daf]]
