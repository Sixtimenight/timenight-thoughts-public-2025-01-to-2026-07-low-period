---
title: "MIUI等定制系统的过度调度易导致误判ANR"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/未响应原因分析__610aae29d7.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/未响应原因分析__610aae29d7|未响应原因分析__610aae29d7]]"
source_range: "lines 1-91"
tags:
  - ai-chat
---

# MIUI等定制系统的过度调度易导致误判ANR

部分手机厂商（如小米MIUI）的增强调度和省电模式可能导致应用线程被意外挂起。这种系统层的优化过度会触发假的未响应提示，而非应用本身存在缺陷。

- 依据：MIUI 增强调度容易误判 ANR；省电模式也可能让APP线程被挂起，然后触发假“未响应”。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/未响应原因分析__610aae29d7|未响应原因分析__610aae29d7]]
