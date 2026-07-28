---
title: "限制上下行带宽可规避运营商 QoS 与机房限流"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/给__cca8750646.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/给__cca8750646|给__cca8750646]]"
source_range: "lines 1-100"
tags:
  - ai-chat
  - networking
  - needs-verification
---

# 限制上下行带宽可规避运营商 QoS 与机房限流

将 Hysteria2 配置的上下行带宽限制在合理范围（如 100Mbps），既能满足日常高清视频需求，又能有效规避运营商的流量整形。同时，这也能防止机房因检测到异常高负载而对连接进行干预。

- 依据：带宽限制在 100Mbps 左右... 不容易被运营商 QOS
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/给__cca8750646|给__cca8750646]]
