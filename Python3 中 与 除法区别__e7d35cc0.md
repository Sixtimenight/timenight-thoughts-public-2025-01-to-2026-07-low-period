---
title: "Python3 中 / 与 // 除法区别"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c|Integer Division Results__c4d811f49c]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - python
  - division
  - type
---

# Python3 中 / 与 // 除法区别

Python3 中 `/` 默认返回浮点数（float），即使操作数都是整数。若需整数结果（地板除），应使用 `//` 操作符。例如 `1/2` 得 0.5（float），`1//2` 得 0（int）。

- 依据：ChatGPT 在回答 1/k 数据类型时说明 Python3 的 / 返回 float，// 返回 int。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c|Integer Division Results__c4d811f49c]]
