---
title: "Clash 用户通过添加 DOMAIN-SUFFIX 规则实现分流"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/全局就能打开了。这该咋办__b0ca4aceee.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/全局就能打开了。这该咋办__b0ca4aceee|全局就能打开了。这该咋办__b0ca4aceee]]"
source_range: "lines 1-75"
tags:
  - ai-chat
  - clash
  - proxy
---

# Clash 用户通过添加 DOMAIN-SUFFIX 规则实现分流

在 Clash 配置文件的 `rules:` 下添加 `- DOMAIN-SUFFIX,bing.com,你的代理分组名` 和 `- DOMAIN-SUFFIX,microsoft.com,你的代理分组名`，或在 UI 界面搜索添加自定义解析规则。

- 依据：Gemini 针对 Clash 用户给出了具体的 YAML 配置和 UI 操作建议
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/全局就能打开了。这该咋办__b0ca4aceee|全局就能打开了。这该咋办__b0ca4aceee]]
