---
title: "Fiddler Loopback Exemption全选不会导致流量超标"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Gaming copilot 故障排查__4bbff255-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Gaming copilot 故障排查__4bbff255-a|Gaming copilot 故障排查__4bbff255-a]]"
source_range: "lines 1-254"
tags:
  - ai-chat
  - windows
  - networking
  - fiddler
  - needs-verification
---

# Fiddler Loopback Exemption全选不会导致流量超标

使用Fiddler的AppContainer Loopback Exemption Utility时，Exempt All仅允许UWP应用走本地代理，不会凭空增加网络流量。流量大小取决于应用实际使用行为，而非豁免本身。DirectX、.Net Framework等系统组件基本不产生网络流量。

- 依据：Claude解释Exempt All只是允许UWP应用走代理，流量多少取决于实际使用，并指出DirectX等组件基本不产生流量
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Gaming copilot 故障排查__4bbff255-a|Gaming copilot 故障排查__4bbff255-a]]
