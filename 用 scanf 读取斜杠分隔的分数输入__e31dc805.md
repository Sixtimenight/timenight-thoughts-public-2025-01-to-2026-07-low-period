---
title: "用 scanf 读取斜杠分隔的分数输入"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed|生成下三角乘法表__8a0669caed]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - C语言
  - 输入处理
  - scanf
---

# 用 scanf 读取斜杠分隔的分数输入

在 C 语言中，可以使用 `scanf("%d/%d", &numerator, &denominator)` 直接读取形如 `12/34` 的分数输入，其中 `/` 作为分隔符被 scanf 自动处理。Python 中对应写法为 `a, b = map(int, input().split('/'))`。

- 依据：用户 11 的题目要求及 ChatGPT 12 中给出的 scanf 格式字符串说明。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed|生成下三角乘法表__8a0669caed]]
