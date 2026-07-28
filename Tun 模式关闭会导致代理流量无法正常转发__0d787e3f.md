---
title: "Tun 模式关闭会导致代理流量无法正常转发"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - vpn
  - v2rayN
  - tun
  - system-proxy
  - troubleshooting
---

# Tun 模式关闭会导致代理流量无法正常转发

v2rayN 的 Tun 模式（系统代理模式）需要保持开启。如果 Tun 模式被关闭，节点虽然显示连接但实际流量不走代理，表现为能连但无法访问目标网站。开启后需确认右下角托盘图标显示系统代理已启用。

- 依据：Claude 57 指出 Tun 模式关了是节点测速失败（-1ms）的原因之一
- 来源：[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]
