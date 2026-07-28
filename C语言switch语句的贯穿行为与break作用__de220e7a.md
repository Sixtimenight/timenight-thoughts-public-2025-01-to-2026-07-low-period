---
title: "C语言switch语句的贯穿行为与break作用"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/空字符意义__20447b14f9.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/空字符意义__20447b14f9|空字符意义__20447b14f9]]"
source_range: "lines 301-436"
tags:
  - ai-chat
  - programming
  - C-language
---

# C语言switch语句的贯穿行为与break作用

`switch`根据表达式的值匹配对应的`case`标签执行。若省略`break`，程序会继续执行后续`case`或`default`的语句块（贯穿行为），直到遇到`break`或`switch`结束。合理使用`break`可以确保只执行匹配的分支。

- 依据：包含switch语句代码示例及省略break导致贯穿行为的说明
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/空字符意义__20447b14f9|空字符意义__20447b14f9]]
