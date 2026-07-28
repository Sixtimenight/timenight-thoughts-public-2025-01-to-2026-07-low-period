---
title: "VPN 客户端兼容性注意事项"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - vpn
  - clients
  - compatibility
---

# VPN 客户端兼容性注意事项

Clash for Windows 不兼容 VLESS 协议，需改用 v2rayN。iOS 推荐 Shadowrocket，安卓推荐 v2rayNG。3X-UI 订阅链接生成的 YAML 对 Clash 无效，需手动导入节点配置。最终可用配置：VLESS + TCP + Reality，Flow 为空，导入 v2rayN。

- 依据：摘要记录了 Clash for Windows 与 VLESS 不兼容、3X-UI 订阅 YAML 无效、最终切换到 v2rayN 的完整问题解决过程。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]
