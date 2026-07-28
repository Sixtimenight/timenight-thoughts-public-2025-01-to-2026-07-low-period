---
title: "Reddit翻译机制分两层：浏览器端和App端"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Reddit翻译机制的网页和App差异__1d039b91-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Reddit翻译机制的网页和App差异__1d039b91-d|Reddit翻译机制的网页和App差异__1d039b91-d]]"
source_range: "lines 1-64"
tags:
  - ai-chat
  - reddit
  - translation
---

# Reddit翻译机制分两层：浏览器端和App端

Reddit的翻译功能不是统一的，而是分层的。浏览器端依赖浏览器自带的翻译工具（如Chrome、Safari），Reddit本身不提供翻译按钮；App端则内置了翻译功能，调用第三方翻译API，能自动检测非本地语言并提示或自动翻译。

- 依据：Claude在对话中解释了Reddit翻译功能的分层架构：网页端依赖浏览器翻译，App端有内置翻译能力。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Reddit翻译机制的网页和App差异__1d039b91-d|Reddit翻译机制的网页和App差异__1d039b91-d]]
