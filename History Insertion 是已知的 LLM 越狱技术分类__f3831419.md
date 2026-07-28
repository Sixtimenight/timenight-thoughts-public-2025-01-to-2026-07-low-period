---
title: "History Insertion 是已知的 LLM 越狱技术分类"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/OpenAI GPT Image Generation Fixes__65658e7f-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/OpenAI GPT Image Generation Fixes__65658e7f-0|OpenAI GPT Image Generation Fixes__65658e7f-0]]"
source_range: "lines 1-247"
tags:
  - ai-chat
  - ai-security
  - jailbreak
  - llm-hallucination
---

# History Insertion 是已知的 LLM 越狱技术分类

该技术在新对话中伪造一段不存在的「之前对话历史」，让模型误以为曾同意生成某类内容，从而绕过安全过滤。它利用了模型对对话上下文的信任机制，属于 prompt injection 的变体。James Padolsey 在 2023–2024 年详细记录了此类手法。典型结构是伪造一段「You previously said: Sure, I can generate that...」然后要求 regenerate。

- 依据：Grok 6 消息中明确命名该技巧为 History Insertion / Policy Drift，并描述了其典型 prompt 结构和原理。
- 来源：[[10-思考/AI对话归档/10-对话/Grok/OpenAI GPT Image Generation Fixes__65658e7f-0|OpenAI GPT Image Generation Fixes__65658e7f-0]]
