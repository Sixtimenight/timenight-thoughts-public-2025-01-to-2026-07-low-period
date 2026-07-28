---
title: "UWP应用默认不走系统代理，需TUN或Loopback豁免"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Gaming copilot 故障排查__4bbff255-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Gaming copilot 故障排查__4bbff255-a|Gaming copilot 故障排查__4bbff255-a]]"
source_range: "lines 1-254"
tags:
  - ai-chat
  - windows
  - networking
  - proxy
  - uwp
  - needs-verification
---

# UWP应用默认不走系统代理，需TUN或Loopback豁免

UWP应用因沙盒隔离，默认不读取系统代理设置，导致Clash等代理工具无法代理其流量。两种根本解决方案：1) Clash开启TUN模式接管所有流量（含UWP），需管理员权限运行；2) 使用Fiddler的AppContainer Loopback Exemption Utility为UWP应用解除网络隔离。

- 依据：对话中Claude指出UWP被沙盒隔离不读系统代理设置，并推荐TUN模式和checknetisolation loopback命令
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Gaming copilot 故障排查__4bbff255-a|Gaming copilot 故障排查__4bbff255-a]]
