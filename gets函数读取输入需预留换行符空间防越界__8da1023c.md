---
title: "gets函数读取输入需预留换行符空间防越界"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Binary to Decimal Converter__173ab56404.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Binary to Decimal Converter__173ab56404|Binary to Decimal Converter__173ab56404]]"
source_range: "lines 1-79"
tags:
  - ai-chat
  - programming
  - needs-verification
---

# gets函数读取输入需预留换行符空间防越界

使用gets函数读取输入时，回车键会占据一个字符位置。因此数组长度应为33而非32，否则会导致数组越界访问。

- 依据：User 1 comment states '回车键占据一个空格 ,数组长度应为33，小了会导致数组越界访问'.
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Binary to Decimal Converter__173ab56404|Binary to Decimal Converter__173ab56404]]
