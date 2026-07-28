---
title: "C语言字母三角形格式错误的修正方法"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/C语言数列求和__cd609818e3.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/C语言数列求和__cd609818e3|C语言数列求和__cd609818e3]]"
source_range: "lines 301-413"
tags:
  - ai-chat
---

# C语言字母三角形格式错误的修正方法

在字母间添加空格但行末最后一个字母后不加空格，可解决因格式问题导致的评测错误。ChatGPT 通过条件 `if (j < i)` 控制空格输出，确保行末无多余空格。

- 依据：ChatGPT 16 的代码修改说明及用户 17 的提交
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/C语言数列求和__cd609818e3|C语言数列求和__cd609818e3]]
