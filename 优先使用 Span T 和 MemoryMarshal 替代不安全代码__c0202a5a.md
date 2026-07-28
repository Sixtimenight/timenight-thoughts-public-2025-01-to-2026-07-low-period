---
title: "优先使用 Span<T> 和 MemoryMarshal 替代不安全代码"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/C#不安全代码内存操作指南__c56af231-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/C#不安全代码内存操作指南__c56af231-b|C#不安全代码内存操作指南__c56af231-b]]"
source_range: "lines 1-150"
tags:
  - ai-chat
---

# 优先使用 Span<T> 和 MemoryMarshal 替代不安全代码

对于大多数内存操作场景，推荐使用 `Span<T>`、`Memory<T>` 和 `MemoryMarshal` 等安全类型，它们能在不启用 `unsafe` 的情况下高效访问连续内存，降低安全风险。

- 依据：Span<T> 和 Memory<T> 及 MemoryMarshal 提供安全的内存访问
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/C#不安全代码内存操作指南__c56af231-b|C#不安全代码内存操作指南__c56af231-b]]
