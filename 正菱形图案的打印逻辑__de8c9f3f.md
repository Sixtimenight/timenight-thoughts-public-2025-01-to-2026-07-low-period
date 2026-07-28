---
title: "正菱形图案的打印逻辑"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed|生成下三角乘法表__8a0669caed]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - programming
  - c-language
---

# 正菱形图案的打印逻辑

打印高度为奇数 n 的正菱形时，需分为上半部分（含中心行）和下半部分。上半部分第 i 行打印 `mid-i` 个空格和 `2*i+1` 个星号，下半部分反向递减。星号之间需保留一个空格以保持图案整齐。

- 依据：ChatGPT 6 提供的正菱形 C 语言代码及逻辑说明
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed|生成下三角乘法表__8a0669caed]]
