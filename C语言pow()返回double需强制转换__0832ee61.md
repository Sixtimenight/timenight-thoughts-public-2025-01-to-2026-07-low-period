---
title: "C语言pow()返回double需强制转换"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/生成3的乘方表__5903f77786.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/生成3的乘方表__5903f77786|生成3的乘方表__5903f77786]]"
source_range: "lines 1-252"
tags:
  - ai-chat
  - c-language
  - type-casting
  - pow-function
---

# C语言pow()返回double需强制转换

math.h 中的 pow() 函数返回 double 类型，若需输出长整型结果，必须使用 (long long) 强制转换，否则直接输出会得到浮点数格式。

- 依据：ChatGPT 2在生成3的乘方表程序中使用 `(long long)pow(3, i)` 进行类型转换，并用 `%lld` 格式输出。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/生成3的乘方表__5903f77786|生成3的乘方表__5903f77786]]
