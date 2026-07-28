---
title: "C 语言中用临时变量实现两变量交换"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/排序地区面积__e52a6cd914.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/排序地区面积__e52a6cd914|排序地区面积__e52a6cd914]]"
source_range: "lines 1-288"
tags:
  - ai-chat
  - c-language
  - variable-swap
---

# C 语言中用临时变量实现两变量交换

交换 a[j] 和 a[j+1] 的值需要三步：t=a[j] 保存原值，a[j]=a[j+1] 覆盖，a[j+1]=t 恢复。这是最基础的交换模式。

- 依据：ChatGPT 10 逐步解释了 t=a[j]; a[j]=a[j+1]; a[j+1]=t 的交换原理
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/排序地区面积__e52a6cd914|排序地区面积__e52a6cd914]]
