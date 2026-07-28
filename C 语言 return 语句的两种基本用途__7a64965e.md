---
title: "C 语言 return 语句的两种基本用途"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/数值溢出取绝对值__1bbdfa90eb.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/数值溢出取绝对值__1bbdfa90eb|数值溢出取绝对值__1bbdfa90eb]]"
source_range: "lines 1-147"
tags:
  - ai-chat
  - c-language
  - return-statement
---

# C 语言 return 语句的两种基本用途

在 C 语言中，return 有两种主要用途：1）从非 void 函数返回一个与返回类型匹配的计算结果；2）在 void 函数中提前终止执行并返回到调用处。对于 void 类型，return 可以省略或单独使用来控制流程。对于带返回值的函数，缺少 return 或返回值无效会导致编译器警告或错误。

- 依据：ChatGPT 8 详细说明了 return 语句在返回值和提前退出函数两种场景下的用法，并给出了 int 和 void 类型的示例。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/数值溢出取绝对值__1bbdfa90eb|数值溢出取绝对值__1bbdfa90eb]]
