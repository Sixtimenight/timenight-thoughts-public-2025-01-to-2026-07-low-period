---
title: "Windows 上系统代理/VPN 会阻止 Tor 桥配置的保存"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - tor
  - proxy
  - windows
  - troubleshooting
---

# Windows 上系统代理/VPN 会阻止 Tor 桥配置的保存

只要系统运行着代理软件（Clash、V2RayN、ShadowSocks 等）或 VPN，Tor 的桥配置就会保存失败（不是连接失败）。需要完全关闭所有代理/VPN 并检查 Windows 手动代理设置（控制面板→Internet 选项→连接→LAN 设置）后再试。

- 依据：ChatGPT 10 列出原因 3 为系统代理/VPN 导致桥设置无法应用。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]
