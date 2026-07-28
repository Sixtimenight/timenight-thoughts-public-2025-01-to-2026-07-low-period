---
title: "Tor 隐藏真实 IP 的原理与局限"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Tor访问百度安全性__ea63c36e2e.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Tor访问百度安全性__ea63c36e2e|Tor访问百度安全性__ea63c36e2e]]"
source_range: "lines 151-320"
tags:
  - ai-chat
  - needs-verification
---

# Tor 隐藏真实 IP 的原理与局限

网站只能看到 Tor 出口节点的 IP，无法获取用户的真实 IP、地理位置或网络运营商信息。但前提是配置正确，未发生 DNS 或 WebRTC 泄露。Tor 浏览器默认关闭 WebRTC 以防止此类泄露。

- 依据：网站只会看到出口节点 IP，完全看不到真实 IP/地理位置；Tor 浏览器已默认关闭 WebRTC
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Tor访问百度安全性__ea63c36e2e|Tor访问百度安全性__ea63c36e2e]]
