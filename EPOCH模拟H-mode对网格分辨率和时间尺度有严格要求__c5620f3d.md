---
title: "EPOCH模拟H-mode对网格分辨率和时间尺度有严格要求"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/EPOCH模拟H-mode关键步骤__d55a8ca0-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/EPOCH模拟H-mode关键步骤__d55a8ca0-8|EPOCH模拟H-mode关键步骤__d55a8ca0-8]]"
source_range: "lines 1-134"
tags:
  - ai-chat
  - computational-physics
---

# EPOCH模拟H-mode对网格分辨率和时间尺度有严格要求

边缘区域需要极高的网格分辨率以解析湍流抑制过程。由于L-H转换和输运垒的形成需要较长时间达到稳态，模拟时间步长需满足CFL条件，且总模拟步数可能需达到数千到百万步。

- 依据：网格分辨率...Δx ≪ ρi...时间步长...满足CFL条件...可能需要数千到百万步
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/EPOCH模拟H-mode关键步骤__d55a8ca0-8|EPOCH模拟H-mode关键步骤__d55a8ca0-8]]
