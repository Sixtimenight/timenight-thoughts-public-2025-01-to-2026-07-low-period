---
title: "暴力移植导致代码效率低下"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd|为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd]]"
source_range: "lines 1-78"
tags:
  - ai-chat
  - tech
  - gaming
---

# 暴力移植导致代码效率低下

R星将精英资源优先用于主机端优化，PC版属于强行翻译。即将针对三核PowerPC优化的代码生硬转换为x86指令，导致代码冗长且CPU读取效率极低。

- 依据：PC版被暴力移植，将写给三核PowerPC的代码用烂翻译软件强行转为x86，导致代码啰唆且CPU读取费劲
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd|为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd]]
