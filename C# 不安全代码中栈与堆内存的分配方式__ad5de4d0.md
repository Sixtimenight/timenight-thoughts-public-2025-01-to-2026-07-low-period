---
title: "C# 不安全代码中栈与堆内存的分配方式"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/C#不安全代码内存操作指南__c56af231-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/C#不安全代码内存操作指南__c56af231-b|C#不安全代码内存操作指南__c56af231-b]]"
source_range: "lines 1-150"
tags:
  - ai-chat
---

# C# 不安全代码中栈与堆内存的分配方式

在 `unsafe` 上下文中，可使用 `stackalloc` 在栈上分配连续内存，或通过 `Marshal.AllocHGlobal` 在非托管堆上分配内存（需手动调用 `FreeHGlobal` 释放）。

- 依据：栈内存分配使用 stackalloc，堆内存分配使用 Marshal.AllocHGlobal
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/C#不安全代码内存操作指南__c56af231-b|C#不安全代码内存操作指南__c56af231-b]]
