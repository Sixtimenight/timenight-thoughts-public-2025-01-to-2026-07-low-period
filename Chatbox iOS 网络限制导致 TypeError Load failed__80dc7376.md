---
title: "Chatbox iOS 网络限制导致 TypeError: Load failed"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Claude API配置填写指南__50b45538-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Claude API配置填写指南__50b45538-2|Claude API配置填写指南__50b45538-2]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - troubleshooting
  - chatbox
  - ios-network
  - needs-verification
---

# Chatbox iOS 网络限制导致 TypeError: Load failed

在 Chatbox iOS 上使用第三方 API 中转时，若配置正确仍报 `TypeError: Load failed (shaco.chat)`，通常不是配置错误，而是 iOS 网络权限或跨域限制导致请求被拦截。建议检查并开启「改善网络兼容性」开关，或考虑更换为更 iOS 兼容的客户端如 OpenCat。

- 依据：Claude 14 将该 TypeError 归因于 iOS 网络限制而非配置错误，并建议打开「改善网络兼容性」开关；Claude 还推荐了 OpenCat 作为替代方案。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Claude API配置填写指南__50b45538-2|Claude API配置填写指南__50b45538-2]]
