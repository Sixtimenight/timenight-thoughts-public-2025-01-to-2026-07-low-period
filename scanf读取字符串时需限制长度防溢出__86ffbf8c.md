---
title: "scanf读取字符串时需限制长度防溢出"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/空字符意义__20447b14f9.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/空字符意义__20447b14f9|空字符意义__20447b14f9]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - c-language
  - security
  - scanf
---

# scanf读取字符串时需限制长度防溢出

scanf的%s格式符不限制输入长度，读取字符串时应指定最大宽度（如%99s）以避免缓冲区溢出。

- 依据：ChatGPT 8在scanf示例中展示%99s的用法并提醒注意缓冲区大小。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/空字符意义__20447b14f9|空字符意义__20447b14f9]]
