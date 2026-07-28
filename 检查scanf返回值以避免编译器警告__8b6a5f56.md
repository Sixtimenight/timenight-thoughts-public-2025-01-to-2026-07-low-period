---
title: "检查scanf返回值以避免编译器警告"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Count digits in integer.__3d9634b9ac.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Count digits in integer.__3d9634b9ac|Count digits in integer.__3d9634b9ac]]"
source_range: "lines 1-145"
tags:
  - ai-chat
  - c-language
  - debugging
---

# 检查scanf返回值以避免编译器警告

在C语言中使用scanf读取输入时，忽略其返回值会触发GCC的-Wunused-result警告。应当检查scanf的返回值是否为1，以确保成功读取了预期的整数，从而提升程序的健壮性。

- 依据：用户报告的GCC警告及ChatGPT提供的修复方案
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Count digits in integer.__3d9634b9ac|Count digits in integer.__3d9634b9ac]]
