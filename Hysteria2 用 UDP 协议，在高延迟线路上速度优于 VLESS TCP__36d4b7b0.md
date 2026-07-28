---
title: "Hysteria2 用 UDP 协议，在高延迟线路上速度优于 VLESS TCP"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - vpn
  - hysteria2
  - udp
  - performance
  - 3x-ui
---

# Hysteria2 用 UDP 协议，在高延迟线路上速度优于 VLESS TCP

Hysteria2 基于 UDP 协议，在高延迟网络（如 RackNerd 普通线路武汉到洛杉矶 150-200ms）上速度表现比 VLESS TCP 更好。3X-UI 面板可直接添加 Hysteria2 入站，无需 SSH 操作，适合作为备用节点与 VLESS 节点并存，按需切换。

- 依据：Claude 63 说明 Hysteria2 用 UDP 协议，速度比 VLESS TCP 快，尤其在高延迟线路上
- 来源：[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]
