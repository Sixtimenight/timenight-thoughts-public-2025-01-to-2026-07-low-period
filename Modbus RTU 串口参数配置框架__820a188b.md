---
title: "Modbus RTU 串口参数配置框架"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/DB9-RJ45线无法充电原因分析__0893363d-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/DB9-RJ45线无法充电原因分析__0893363d-8|DB9-RJ45线无法充电原因分析__0893363d-8]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - modbus
  - serial-config
  - troubleshooting
---

# Modbus RTU 串口参数配置框架

标准Modbus RTU通信需配置：端口（COMx）、波特率（9600/19200/38400）、数据位（8）、停止位（1）、校验位（None/Even/Odd）、超时（1000ms）。参数必须与从机设备完全一致，差异会导致CRC校验错误或数据乱码。

- 依据：untrusted_transcript中软件配置部分的参数表及CRC错误排查说明
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/DB9-RJ45线无法充电原因分析__0893363d-8|DB9-RJ45线无法充电原因分析__0893363d-8]]
