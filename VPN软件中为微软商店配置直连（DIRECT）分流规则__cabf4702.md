---
title: "VPN软件中为微软商店配置直连（DIRECT）分流规则"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/微软商店无法打开__59d8b7c2-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/微软商店无法打开__59d8b7c2-0|微软商店无法打开__59d8b7c2-0]]"
source_range: "lines 1-166"
tags:
  - ai-chat
  - vpn
  - troubleshooting
  - windows
---

# VPN软件中为微软商店配置直连（DIRECT）分流规则

在VPN软件的分流/规则设置中，将microsoft.com及相关域名加入DIRECT直连列表。具体路径：Clash → 规则加microsoft.com为DIRECT；V2Ray/V2RayN → 路由设置加直连规则；Shadowrocket类 → 绕过规则加*.microsoft.com。

- 依据：Claude在对话末尾建议通过VPN的分流规则让商店流量走直连，并给出了Clash、V2Ray/V2RayN、Shadowrocket的具体配置方向。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/微软商店无法打开__59d8b7c2-0|微软商店无法打开__59d8b7c2-0]]
