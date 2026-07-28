---
title: "int *p, q, r; 只定义了一个指针变量 p"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c|Integer Division Results__c4d811f49c]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - c-language
  - pointers
  - declaration
---

# int *p, q, r; 只定义了一个指针变量 p

在 C 语言中，`int *p, q, r;` 这条语句里，只有 `p` 是指向整型的指针变量，而 `q` 和 `r` 是普通的整型变量。星号 `*` 只绑定在它紧邻的变量名上，因此要定义三个指针变量必须写成 `int *p, *q, *r;`。这是初学者常见的声明误解。

- 依据：ChatGPT 18 指出 `int *p, q, r;` 中只有 p 是指针变量，q 和 r 是整型变量，并给出正确写法 `int *p, *q, *r;`
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Integer Division Results__c4d811f49c|Integer Division Results__c4d811f49c]]
