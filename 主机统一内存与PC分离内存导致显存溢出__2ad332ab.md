---
title: "主机统一内存与PC分离内存导致显存溢出"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd|为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd]]"
source_range: "lines 1-78"
tags:
  - ai-chat
  - tech
  - gaming
---

# 主机统一内存与PC分离内存导致显存溢出

Xbox 360采用512MB统一内存，而PC内存与显存分离。移植时未重写内存分配逻辑，导致PC端显存溢出和纹理加载延迟，即使现代显卡运行原版仍会遇到掉帧。

- 依据：Xbox 360统一内存与PC分离内存架构差异，移植时未重写内存分配逻辑导致显存溢出和贴图延迟
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd|为什么 GTA4 在 PC 上的优化非常糟糕？__a5c4bc3cbd]]
