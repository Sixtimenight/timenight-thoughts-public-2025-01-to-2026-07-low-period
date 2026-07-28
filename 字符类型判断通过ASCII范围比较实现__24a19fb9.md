---
title: "字符类型判断通过ASCII范围比较实现"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed|生成下三角乘法表__8a0669caed]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - c-language
  - character-classification
  - ascii
---

# 字符类型判断通过ASCII范围比较实现

判断字符类型时，用范围比较即可：'0'<='c'<='9' 为数字，'A'<='c'<='Z' 为大写字母，'a'<='c'<='z' 为小写字母，否则为其他字符。无需查表或复杂逻辑。

- 依据：untrusted_transcript 中 ChatGPT 22 给出的字符类型判断程序
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed|生成下三角乘法表__8a0669caed]]
