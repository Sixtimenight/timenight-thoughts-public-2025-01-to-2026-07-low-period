---
title: "BD共享数据库应采用线索档案库与Outreach记录库分离的动静分离架构"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/对于一个 BD 来说，分开 KOL 和直客的，然后又记载了线索和 outreach 的，一个数据库应该怎么写？我这是一个共享的数据库，要让别人看到的。__dedf9eee64.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/对于一个 BD 来说，分开 KOL 和直客的，然后又记载了线索和 outreach 的，一个数据库应该怎么写？我这是一个共享的数据库，要让别人看到的。__dedf9eee64|对于一个 BD 来说，分开 KOL 和直客的，然后又记载了线索和 outreach 的，一个数据库应该怎么写？我这是一个共享的数据库，要让别人看到的。__dedf9eee64]]"
source_range: "lines 1-62"
tags:
  - ai-chat
  - database-design
---

# BD共享数据库应采用线索档案库与Outreach记录库分离的动静分离架构

静态表记录客户客观事实与状态，动态表记录每次触达动作与反馈，两者通过线索名称关联。这种分离避免了信息堆砌，便于团队快速检索与统计。

- 依据：Gemini建议建立两个相互关联的表：静态的【线索档案库】和动态的【Outreach跟进记录库】。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/对于一个 BD 来说，分开 KOL 和直客的，然后又记载了线索和 outreach 的，一个数据库应该怎么写？我这是一个共享的数据库，要让别人看到的。__dedf9eee64|对于一个 BD 来说，分开 KOL 和直客的，然后又记载了线索和 outreach 的，一个数据库应该怎么写？我这是一个共享的数据库，要让别人看到的。__dedf9eee64]]
