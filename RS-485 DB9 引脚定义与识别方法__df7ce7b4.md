---
title: "RS-485 DB9 引脚定义与识别方法"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/DB9-RJ45线无法充电原因分析__0893363d-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/DB9-RJ45线无法充电原因分析__0893363d-8|DB9-RJ45线无法充电原因分析__0893363d-8]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - rs-485
  - db9
  - pinout
  - hardware
---

# RS-485 DB9 引脚定义与识别方法

RS-485的DB9最常见配置是引脚8为A+（差分正极）、引脚9为B-（差分负极）、引脚5为GND。但部分设备可能使用引脚1和2作为A/B。手册缺失时可用万用表测量：RS-485空闲时A-B间电压约0.2-2V。

- 依据：untrusted_transcript中RS-485 DB9引脚定义表格及测量建议
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/DB9-RJ45线无法充电原因分析__0893363d-8|DB9-RJ45线无法充电原因分析__0893363d-8]]
