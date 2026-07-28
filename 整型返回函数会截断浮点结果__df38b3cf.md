---
title: "整型返回函数会截断浮点结果"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Calculate Pointer Comparison Result__55e655c0e8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Calculate Pointer Comparison Result__55e655c0e8|Calculate Pointer Comparison Result__55e655c0e8]]"
source_range: "lines 1-134"
tags:
  - ai-chat
  - programming
  - c-cpp
  - needs-verification
---

# 整型返回函数会截断浮点结果

当函数声明返回 `int` 类型但内部计算结果为 `double` 时，返回值会发生隐式类型转换。小数部分会被直接截断，只保留整数部分。例如 `17.8` 转换为 `int` 后结果为 `17`。

- 依据：`max` 函数返回 `z`（17.8），但返回类型为 `int`，故 `c` 的值为 `17`。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Calculate Pointer Comparison Result__55e655c0e8|Calculate Pointer Comparison Result__55e655c0e8]]
