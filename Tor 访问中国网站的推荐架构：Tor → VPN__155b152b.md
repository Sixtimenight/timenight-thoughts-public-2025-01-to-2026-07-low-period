---
title: "Tor 访问中国网站的推荐架构：Tor → VPN"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Tor访问百度安全性__ea63c36e2e.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Tor访问百度安全性__ea63c36e2e|Tor访问百度安全性__ea63c36e2e]]"
source_range: "lines 151-320"
tags:
  - ai-chat
  - needs-verification
---

# Tor 访问中国网站的推荐架构：Tor → VPN

为防止出口节点窥探并确保 HTTPS 正常工作，推荐使用 Tor → VPN → 目标网站的链路。此架构下，VPN 隐藏了 Tor 出口节点的特征，网站看到正常 IP 且 HTTPS 加密正常，出口节点无法看到用户访问了百度。

- 依据：强烈建议用 Tor → VPN → 百度；百度看到的是 VPN 的正常 IP，HTTPS 正常工作，出口节点看不到你去百度
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Tor访问百度安全性__ea63c36e2e|Tor访问百度安全性__ea63c36e2e]]
