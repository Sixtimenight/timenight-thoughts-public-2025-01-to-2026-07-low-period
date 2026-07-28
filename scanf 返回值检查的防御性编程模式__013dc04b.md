---
title: "scanf 返回值检查的防御性编程模式"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Calculate _( x^n _) function.__a77d859a69.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Calculate _( x^n _) function.__a77d859a69|Calculate _( x^n _) function.__a77d859a69]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - c-programming
  - defensive-programming
  - input-validation
---

# scanf 返回值检查的防御性编程模式

scanf 返回成功读取的项数，应检查其返回值是否等于预期数量。若不等于预期，输出错误信息并返回非零错误码，避免使用未初始化的变量。

- 依据：ChatGPT 5 指出应检查 scanf 返回值：if(scanf("%lf %d", &x, &n) != 2) { printf("输入错误\n"); return 1; }
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Calculate _( x^n _) function.__a77d859a69|Calculate _( x^n _) function.__a77d859a69]]
