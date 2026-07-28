---
title: "Flow 字段必须在服务端和客户端保持一致"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - vpn
  - 3x-ui
  - v2rayN
  - flow
  - xtls
  - troubleshooting
---

# Flow 字段必须在服务端和客户端保持一致

3X-UI 面板中节点的 Flow 设置（如 xtls-rprx-vision 或 无/空）必须与 v2rayN 客户端中对应节点的 Flow 设置完全一致。不一致会导致连接被远程主机强制断开（connection was forcibly closed by the remote host）。修改后需两端都保存并重启服务。

- 依据：Claude 55 建议将 Flow 改为 xtls-rprx-vision，后 Claude 59 指出改回空并保持两端一致才解决问题
- 来源：[[10-思考/AI对话归档/10-对话/Claude/个人VPN服务器选择评估__abd7ed48-e|个人VPN服务器选择评估__abd7ed48-e]]
