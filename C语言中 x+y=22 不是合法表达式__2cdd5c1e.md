---
title: "C语言中 x+y=22 不是合法表达式"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c|Integer Division Results__c4d811f49c]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - c-language
  - assignment
  - syntax
---

# C语言中 x+y=22 不是合法表达式

`x + y = 22` 不是合法的 C 表达式，因为 `x + y` 是一个值而非变量，不能作为赋值目标。若要判断和是否为 22 应用 `==`（如 `if (x + y == 22)`）；若要赋值应先计算和再赋给一个变量（如 `z = x + y`）。

- 依据：用户问 x+y=22 是否合法，ChatGPT 解释赋值运算符左右侧要求并给出正确写法。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c|Integer Division Results__c4d811f49c]]
