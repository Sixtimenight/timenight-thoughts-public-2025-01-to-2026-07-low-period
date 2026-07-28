---
title: "Kiro 因 Bedrock 限制无法使用 web search"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Kiro 是什么__57affc46-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Kiro 是什么__57affc46-6|Kiro 是什么__57affc46-6]]"
source_range: "lines 126-425"
tags:
  - ai-chat
  - kiro
  - bedrock
  - web-search
---

# Kiro 因 Bedrock 限制无法使用 web search

Kiro 底层运行在 Amazon Bedrock 上，而 Bedrock 不支持 web search tool，因此 Kiro 内 Claude 的联网能力受平台限制，与直接调用 Anthropic API 不同。

- 依据：Claude 在对话中明确指出 Kiro 走 Bedrock，Bedrock 不支持 web search
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Kiro 是什么__57affc46-6|Kiro 是什么__57affc46-6]]
