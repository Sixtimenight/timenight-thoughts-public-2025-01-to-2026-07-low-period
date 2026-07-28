---
title: "Modbus RTU 串口参数配置原则"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/DB9-RJ45线无法充电原因分析__0893363d-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/DB9-RJ45线无法充电原因分析__0893363d-8|DB9-RJ45线无法充电原因分析__0893363d-8]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - needs-verification
---

# Modbus RTU 串口参数配置原则

串口通信参数必须与设备完全一致，包括波特率、数据位、停止位和校验位。典型配置示例为 9600 波特率、8 位数据、1 位停止位、无校验。参数不匹配会导致无响应或数据错误。

- 依据：波特率、数据位、停止位、校验位必须与设备完全一致
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/DB9-RJ45线无法充电原因分析__0893363d-8|DB9-RJ45线无法充电原因分析__0893363d-8]]
