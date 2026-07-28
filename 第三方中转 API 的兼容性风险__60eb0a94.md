---
title: "第三方中转 API 的兼容性风险"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/群友搞的，怎么用，我这个claude code能用吗？__32a525e68e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/群友搞的，怎么用，我这个claude code能用吗？__32a525e68e|群友搞的，怎么用，我这个claude code能用吗？__32a525e68e]]"
source_range: "lines 1-72"
tags:
  - ai-chat
  - api-proxy
  - compatibility
---

# 第三方中转 API 的兼容性风险

第三方中转平台的接口可能未完全兼容 Claude 最新的本地文件读写和工具调用协议，运行期间可能出现 `tool_choice` 或 `headers` 相关的错误。

- 依据：Gemini 2 提示了中转平台接口不兼容的潜在错误类型。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/群友搞的，怎么用，我这个claude code能用吗？__32a525e68e|群友搞的，怎么用，我这个claude code能用吗？__32a525e68e]]
