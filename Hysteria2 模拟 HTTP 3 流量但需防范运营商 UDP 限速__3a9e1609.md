---
title: "Hysteria2 模拟 HTTP/3 流量但需防范运营商 UDP 限速"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/搞个hysteria2速度提升多大__ad1a340122.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/搞个hysteria2速度提升多大__ad1a340122|搞个hysteria2速度提升多大__ad1a340122]]"
source_range: "lines 1-80"
tags:
  - ai-chat
  - needs-verification
---

# Hysteria2 模拟 HTTP/3 流量但需防范运营商 UDP 限速

Hysteria2 模拟 HTTP/3 流量以增强抗封锁性，但部分运营商（如移动）对 UDP 流量有严重 QOS 限制。应对策略是在配置中开启混淆并将端口伪装为 443，以规避运营商对异常 UDP 流量的检测与中断。

- 依据：Gemini 提到 Hy2 模拟 HTTP/3 抗封锁，同时警告移动和部分电信对 UDP 流量有杀心，建议开启 obfs 并使用 443 端口
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/搞个hysteria2速度提升多大__ad1a340122|搞个hysteria2速度提升多大__ad1a340122]]
