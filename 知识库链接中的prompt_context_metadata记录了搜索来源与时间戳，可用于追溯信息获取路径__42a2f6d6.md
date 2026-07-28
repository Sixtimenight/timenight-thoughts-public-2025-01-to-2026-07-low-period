---
title: "知识库链接中的prompt_context_metadata记录了搜索来源与时间戳，可用于追溯信息获取路径"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/党言川为何没有留下回忆录__9593a6ad-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/党言川为何没有留下回忆录__9593a6ad-f|党言川为何没有留下回忆录__9593a6ad-f]]"
source_range: "lines 426-475"
tags:
  - ai-chat
  - metadata
  - provenance
  - needs-verification
---

# 知识库链接中的prompt_context_metadata记录了搜索来源与时间戳，可用于追溯信息获取路径

每条knowledge条目都携带prompt_context_metadata，包含search_provider（如anthropic）、url、以及可选的age字段（如August 15, 2023）。这些元数据可用于评估信息的时效性与检索来源，但本身不构成对内容真实性的背书。

- 依据：untrusted_transcript中各knowledge对象均含prompt_context_metadata字段，部分含age字段
- 来源：[[10-思考/AI对话归档/10-对话/Claude/党言川为何没有留下回忆录__9593a6ad-f|党言川为何没有留下回忆录__9593a6ad-f]]
