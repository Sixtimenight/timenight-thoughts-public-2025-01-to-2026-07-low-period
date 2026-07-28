---
title: "Clash for Windows 解决微软商店问题的推荐方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/微软商店梯子连接问题__1333bc9f-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/微软商店梯子连接问题__1333bc9f-4|微软商店梯子连接问题__1333bc9f-4]]"
source_range: "lines 1-164"
tags:
  - ai-chat
  - clash-for-windows
  - tun-mode
  - microsoft-store
  - troubleshooting
---

# Clash for Windows 解决微软商店问题的推荐方案

在 Clash for Windows 中开启 TUN 模式（需先装好 Service Mode），使 UWP 流量被虚拟网卡接管，从而受规则控制。备选方案：在规则列表中添加微软相关域名直连规则（microsoft.com、windowsupdate.com、msftconnecttest.com、akadns.net），避免 DNS 被代理干扰。

- 依据：Claude 提供 CFW 具体的 TUN 开启路径和 YAML 直连规则配置。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/微软商店梯子连接问题__1333bc9f-4|微软商店梯子连接问题__1333bc9f-4]]
