---
title: "C/C++中外部声明的变量可在多个for循环中复用"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/For Loop Scope Clarification__95cd7b3456.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/For Loop Scope Clarification__95cd7b3456|For Loop Scope Clarification__95cd7b3456]]"
source_range: "lines 1-88"
tags:
  - ai-chat
---

# C/C++中外部声明的变量可在多个for循环中复用

若在for循环外部声明了变量（如int i），该变量可在多个for循环中重复用作循环变量，每次循环都会更新其值并影响后续循环的初始状态。

- 依据：ChatGPT确认C/C++外部声明的int i可在多个for循环中复用
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/For Loop Scope Clarification__95cd7b3456|For Loop Scope Clarification__95cd7b3456]]
