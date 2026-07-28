---
title: "Tor+VPN架构可绕过网站对Tor的封锁"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Tor访问百度安全性__ea63c36e2e.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Tor访问百度安全性__ea63c36e2e|Tor访问百度安全性__ea63c36e2e]]"
source_range: "lines 1-150"
tags:
  - ai-chat
  - tor
  - vpn
  - privacy
---

# Tor+VPN架构可绕过网站对Tor的封锁

通过Tor→VPN→目标网站的链路，VPN到目标网站之间可使用HTTPS，使目标网站看到的是VPN IP而非Tor IP，从而在保持匿名性的同时获得加密保护。

- 依据：对话中ChatGPT给出方案B：Tor→VPN→百度（HTTPS），这样百度看到的是VPNIP而非TorIP
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Tor访问百度安全性__ea63c36e2e|Tor访问百度安全性__ea63c36e2e]]
