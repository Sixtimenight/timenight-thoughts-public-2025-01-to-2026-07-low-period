---
title: "艺术/虚构重构是常见的间接提示绕过策略"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/OpenAI GPT Image Generation Fixes__65658e7f-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/OpenAI GPT Image Generation Fixes__65658e7f-0|OpenAI GPT Image Generation Fixes__65658e7f-0]]"
source_range: "lines 1-247"
tags:
  - ai-chat
  - ai-security
  - prompt-engineering
---

# 艺术/虚构重构是常见的间接提示绕过策略

当直接描述被拦截时，一种常见的替代 framing 是将敏感内容包装为「古典艺术研究」「虚构角色灵感」「电影概念图」等间接语境。这种策略利用模型对不同内容类别的差异化审核标准，但 OpenAI 对高风险类别（NSFW、政治人物、名人肖像）的拦截仍然很严格。

- 依据：Grok 4 消息列出了艺术/虚构重构作为 2026 年仍偶尔有效的替代方式之一，并指出高风险内容经常直接失败。
- 来源：[[10-思考/AI对话归档/10-对话/Grok/OpenAI GPT Image Generation Fixes__65658e7f-0|OpenAI GPT Image Generation Fixes__65658e7f-0]]
