---
title: "switch 语句的贯穿执行特性"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/位数统计程序__1663084334.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/位数统计程序__1663084334|位数统计程序__1663084334]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - C语言
  - switch
  - fall-through
---

# switch 语句的贯穿执行特性

C 语言中 switch 每个 case 分支若缺少 break，会继续执行后续 case 和 default 分支。题中 i=12 依次执行 case 12、case 11、default 各 i+=1，最终 i=16。编写 switch 时应显式使用 break 防止意外贯穿。

- 依据：用户 52 给出 switch 无 break 示例，ChatGPT 51 答案为 D.16
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/位数统计程序__1663084334|位数统计程序__1663084334]]
