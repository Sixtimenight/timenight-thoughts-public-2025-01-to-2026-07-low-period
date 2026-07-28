---
title: "sizeof 计算数组元素个数"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Express Value of Expression__c855a7f98a.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Express Value of Expression__c855a7f98a|Express Value of Expression__c855a7f98a]]"
source_range: "lines 1-292"
tags:
  - ai-chat
  - c-language
  - array
  - sizeof
---

# sizeof 计算数组元素个数

在C语言中，`sizeof(a)/sizeof(int)` 和 `sizeof(a)/sizeof(a[0])` 均可计算数组 `a` 的元素个数。前者用元素类型大小除，后者用首元素大小除，两者等价。

- 依据：题目4中选项C和D均为正确的元素个数计算方式
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Express Value of Expression__c855a7f98a|Express Value of Expression__c855a7f98a]]
