---
title: "VPS 速度慢通常源于拥塞算法未开启、线路绕路或被 QoS 限速"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/我的vps速度还不如几块钱的机场__902186e778.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/我的vps速度还不如几块钱的机场__902186e778|我的vps速度还不如几块钱的机场__902186e778]]"
source_range: "lines 1-65"
tags:
  - ai-chat
  - needs-verification
---

# VPS 速度慢通常源于拥塞算法未开启、线路绕路或被 QoS 限速

Linux 默认 TCP 拥塞算法在丢包时会保守减速，需开启 BBR 优化；部分海外 VPS 存在绕道欧洲回国的路由问题；未伪装的流量易被运营商 QoS 限速。

- 依据：VPS 速度慢的三个常见病因（BBR、绕路、QoS）
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/我的vps速度还不如几块钱的机场__902186e778|我的vps速度还不如几块钱的机场__902186e778]]
