---
title: "32位有符号整型中 abs(INT_MIN) 仍为 INT_MIN"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/数值溢出取绝对值__1bbdfa90eb.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/数值溢出取绝对值__1bbdfa90eb|数值溢出取绝对值__1bbdfa90eb]]"
source_range: "lines 1-147"
tags:
  - ai-chat
  - c-language
  - integer-overflow
  - abs
---

# 32位有符号整型中 abs(INT_MIN) 仍为 INT_MIN

在32位有符号整型（int）中，INT_MIN 为 -2147483648，其理论绝对值 2147483648 超出了 int 的表示范围。因此调用 abs(-2147483648) 无法返回正确的正数，结果仍然是 -2147483648。这是由于二的补码表示方式导致的整数环绕，对已经溢出的负数取绝对值不会得到正数。

- 依据：ChatGPT 6 解释了在 C 语言中对 -2147483648 使用 abs 函数时，由于 2147483648 无法在32位 int 中表示，结果会再次溢出并返回 -2147483648。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/数值溢出取绝对值__1bbdfa90eb|数值溢出取绝对值__1bbdfa90eb]]
