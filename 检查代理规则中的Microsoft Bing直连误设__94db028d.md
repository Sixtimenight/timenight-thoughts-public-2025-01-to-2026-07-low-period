---
title: "检查代理规则中的Microsoft/Bing直连误设"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/全局就能打开了。这该咋办__b0ca4aceee.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/全局就能打开了。这该咋办__b0ca4aceee|全局就能打开了。这该咋办__b0ca4aceee]]"
source_range: "lines 76-80"
tags:
  - ai-chat
  - proxy
  - troubleshooting
  - network-rules
---

# 检查代理规则中的Microsoft/Bing直连误设

在代理订阅的分组规则中，若将Microsoft或Bing规则误勾选为“Direct (直连)”，可能导致全局访问异常。排查时应确认这些规则开关处于正确状态，而非直连模式，以确保节点能正常通过规则路由。

- 依据：代理分组中Microsoft/Bing开关误选Direct直连导致全局问题
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/全局就能打开了。这该咋办__b0ca4aceee|全局就能打开了。这该咋办__b0ca4aceee]]
