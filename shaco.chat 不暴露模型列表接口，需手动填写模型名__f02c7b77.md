---
title: "shaco.chat 不暴露模型列表接口，需手动填写模型名"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Claude API配置填写指南__50b45538-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Claude API配置填写指南__50b45538-2|Claude API配置填写指南__50b45538-2]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - api-config
  - shaco.chat
  - model-selection
  - needs-verification
---

# shaco.chat 不暴露模型列表接口，需手动填写模型名

shaco.chat 不提供模型列表端点，因此 Chatbox 客户端中的「获取模型」按钮无法拉取可用模型。用户必须手动在 shaco.chat 后台查看支持的模型名称，然后在客户端中填入，如 `claude-sonnet-4-6` 或 `claude-opus-4-7`。

- 依据：Claude 22 明确说明 shaco.chat 不支持模型列表接口，只能手动填；Claude 10 推荐了 claude-sonnet-4-6 作为性价比选择。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Claude API配置填写指南__50b45538-2|Claude API配置填写指南__50b45538-2]]
