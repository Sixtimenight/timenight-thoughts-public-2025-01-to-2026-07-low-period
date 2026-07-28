---
title: "UWP 应用默认绕过系统代理导致微软商店无法通过普通代理访问"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/微软商店梯子连接问题__1333bc9f-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/微软商店梯子连接问题__1333bc9f-4|微软商店梯子连接问题__1333bc9f-4]]"
source_range: "lines 1-164"
tags:
  - ai-chat
  - networking
  - uwp
  - proxy
  - microsoft-store
---

# UWP 应用默认绕过系统代理导致微软商店无法通过普通代理访问

微软商店是 UWP 应用，受 Windows 网络隔离机制保护，默认不遵守系统代理设置。开启梯子后系统代理生效，但 UWP 应用仍直连，且代理可能改变 DNS 或网络环境使其更差。根本原因是 UWP 的沙盒网络栈与系统代理层隔离。

- 依据：Claude 解释微软商店使用 UWP 网络隔离，无法通过普通系统代理上网，开梯子后反而连不上微软服务器。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/微软商店梯子连接问题__1333bc9f-4|微软商店梯子连接问题__1333bc9f-4]]
