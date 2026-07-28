---
title: "C语言 % 运算符不能用于 double 类型"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c|Integer Division Results__c4d811f49c]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - c-language
  - operators
  - floating-point
---

# C语言 % 运算符不能用于 double 类型

`%` 取模运算符仅适用于整数类型。若变量为 `double`，使用 `x % 2` 不符合 C 语法。应使用 `math.h` 中的 `fmod(x, y)` 函数对浮点数进行取模运算。

- 依据：用户问 double x; 时 x%2 是否合法，ChatGPT 解释 % 仅适用于整数并推荐 fmod()。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c|Integer Division Results__c4d811f49c]]
