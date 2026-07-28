---
title: "Claude.ai的记忆功能是产品层而非模型原生"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Claude免费额度变少的原因和优化方法__f4052ec7-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Claude免费额度变少的原因和优化方法__f4052ec7-3|Claude免费额度变少的原因和优化方法__f4052ec7-3]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - claude
  - memory
---

# Claude.ai的记忆功能是产品层而非模型原生

claude.ai的memory功能属于产品层特性，不是模型本身的能力。在API中转（relay）场景中，需要通过system prompt自行管理背景上下文。

- 依据：Claude在对话中明确解释memory是product-layer feature而非model-native
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Claude免费额度变少的原因和优化方法__f4052ec7-3|Claude免费额度变少的原因和优化方法__f4052ec7-3]]
