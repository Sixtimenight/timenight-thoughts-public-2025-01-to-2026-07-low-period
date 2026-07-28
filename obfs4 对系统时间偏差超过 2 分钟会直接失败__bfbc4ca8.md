---
title: "obfs4 对系统时间偏差超过 2 分钟会直接失败"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - tor
  - obfs4
  - time-sync
---

# obfs4 对系统时间偏差超过 2 分钟会直接失败

obfs4 握手对时间同步非常敏感，Windows/macOS 系统时间与时区必须正确并已同步，偏差超过 2 分钟桥会直接失败。需确保时间同步开启且时区正确（如 UTC+8）。

- 依据：原文第④节明确指出时间偏差超过 2 分钟桥会直接失败。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]
