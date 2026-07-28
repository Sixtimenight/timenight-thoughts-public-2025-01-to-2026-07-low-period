---
title: "gets函数已废弃且不安全"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/空字符意义__20447b14f9.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/空字符意义__20447b14f9|空字符意义__20447b14f9]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - c-language
  - security
  - buffer-overflow
---

# gets函数已废弃且不安全

gets函数不检查缓冲区大小，容易导致缓冲区溢出，C11标准已将其废弃，应使用fgets代替。

- 依据：ChatGPT 4和ChatGPT 8均指出gets不安全、C11已废弃，推荐用fgets替代。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/空字符意义__20447b14f9|空字符意义__20447b14f9]]
