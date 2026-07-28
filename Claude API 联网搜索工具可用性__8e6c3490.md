---
title: "Claude API 联网搜索工具可用性"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Kiro 是什么__57affc46-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Kiro 是什么__57affc46-6|Kiro 是什么__57affc46-6]]"
source_range: "lines 126-425"
tags:
  - ai-chat
  - claude-api
  - web-search
  - bedrock
---

# Claude API 联网搜索工具可用性

web search tool 在 Claude API、AWS Claude Platform、Microsoft Foundry 上可用；在 Amazon Bedrock 和 Vertex AI 上不可用（Vertex 仅有基础版）。使用方式是在 API 请求的 tools 数组中加入 {"type": "web_search_20250305", "name": "web_search"}。模型自行决定何时调用，开发者不能直接触发。

- 依据：来自 platform.claude.com/docs 和 docs.claude.com 的工具文档
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Kiro 是什么__57affc46-6|Kiro 是什么__57affc46-6]]
