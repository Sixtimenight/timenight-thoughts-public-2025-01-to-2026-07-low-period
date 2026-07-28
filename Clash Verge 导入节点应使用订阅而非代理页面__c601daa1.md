---
title: "Clash Verge 导入节点应使用订阅而非代理页面"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - vpn
  - clash-verge
  - vless
  - subscription
---

# Clash Verge 导入节点应使用订阅而非代理页面

Clash Verge 的代理页面用于选择已有订阅中的节点，不是添加单个节点的入口。正确做法：在订阅页面右上角点"新建"，将 Subscription URL 粘贴进去保存更新，节点会自动作为订阅配置导入。直接粘贴 VLESS 链接到代理页面会导致格式不识别。

- 依据：Claude 43 指出代理页面没有添加单个节点的入口，应使用 Subscription URL 导入
- 来源：[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]
