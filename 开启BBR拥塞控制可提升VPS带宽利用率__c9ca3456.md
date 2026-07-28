---
title: "开启BBR拥塞控制可提升VPS带宽利用率"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/我的racknerd搭的服务器没有vpn快咋办__5da5703b0e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/我的racknerd搭的服务器没有vpn快咋办__5da5703b0e|我的racknerd搭的服务器没有vpn快咋办__5da5703b0e]]"
source_range: "lines 1-87"
tags:
  - ai-chat
---

# 开启BBR拥塞控制可提升VPS带宽利用率

在终端检查`sysctl net.ipv4.tcp_congestion_control`，若非bbr则修改sysctl.conf开启BBR算法。开启后网页首字节时间会有明显改善，是解决低价VPS速度慢的基础步骤。

- 依据：Gemini建议开启BBR加速，检查并修改sysctl.conf开启bbr
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/我的racknerd搭的服务器没有vpn快咋办__5da5703b0e|我的racknerd搭的服务器没有vpn快咋办__5da5703b0e]]
