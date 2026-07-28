---
title: "Claude Code 第三方 API 后端兼容性要求"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Claude Code Windows版使用__715bd5296f.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Claude Code Windows版使用__715bd5296f|Claude Code Windows版使用__715bd5296f]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - api-integration
  - needs-verification
---

# Claude Code 第三方 API 后端兼容性要求

第三方模型接口必须支持 Anthropic Messages API 格式才能被 Claude Code 直接连接。OpenAI 格式的 /v1/chat/completions 或 /v1/responses 接口不能直接对接，需要通过 LiteLLM 等网关转换为 Anthropic 格式。AWS Bedrock 和 Google Vertex AI 是官方兼容的第三方后端。

- 依据：ChatGPT回复说明第三方API需满足Anthropic Messages API格式、官方Bedrock/Vertex AI或通过LiteLLM转换层
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Claude Code Windows版使用__715bd5296f|Claude Code Windows版使用__715bd5296f]]
