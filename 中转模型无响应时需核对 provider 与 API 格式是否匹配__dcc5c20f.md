---
title: "中转模型无响应时需核对 provider 与 API 格式是否匹配"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8|嘉年华后的懒惰和无力感__1d82ab99-8]]"
source_range: "lines 1501-1591"
tags:
  - ai-chat
  - config-debug
  - provider-mismatch
---

# 中转模型无响应时需核对 provider 与 API 格式是否匹配

当模型配置了中转 baseUrl 但发送后无任何回复（空白响应），可能是 provider 字段与实际 API 格式不匹配。例如将 OpenAI 兼容的中转配置为 anthropic provider，会导致请求格式错误而静默失败。排查时应先确认中转平台支持的模型列表和 API 格式，再调整 config.yaml 中的 provider 和 model 字段。

- 依据：对话中用户配置了 OpenAI 兼容的中转，但初始 config.yaml 使用了 anthropic provider，导致消息发出后空白无回复；用户澄清后才确认是 OpenAI 格式。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8|嘉年华后的懒惰和无力感__1d82ab99-8]]
