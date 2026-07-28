---
title: "在EPOCH中模拟H-mode需配置自洽电场与边缘物理条件"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/EPOCH模拟H-mode关键步骤__d55a8ca0-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/EPOCH模拟H-mode关键步骤__d55a8ca0-8|EPOCH模拟H-mode关键步骤__d55a8ca0-8]]"
source_range: "lines 1-134"
tags:
  - ai-chat
  - plasma-physics
  - pic-simulation
---

# 在EPOCH中模拟H-mode需配置自洽电场与边缘物理条件

使用EPOCH模拟H-mode时，需设置初始等离子体参数以确保边缘梯度陡峭，并配置托卡马克磁场位形。必须自洽求解径向电场以形成剪切，同时需考虑中性粒子与鞘层效应等边缘物理过程，因为这些因素直接影响H-mode的触发与维持。

- 依据：自洽电场...EPOCH的PIC算法会自洽求解电场...边缘物理...中性粒子作用...鞘层效应
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/EPOCH模拟H-mode关键步骤__d55a8ca0-8|EPOCH模拟H-mode关键步骤__d55a8ca0-8]]
