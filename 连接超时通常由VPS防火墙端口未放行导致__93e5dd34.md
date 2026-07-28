---
title: "连接超时通常由VPS防火墙端口未放行导致"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/vps搭完了现在不会用啊__e97950044f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/vps搭完了现在不会用啊__e97950044f|vps搭完了现在不会用啊__e97950044f]]"
source_range: "lines 1-94"
tags:
  - ai-chat
  - troubleshooting
  - vps
  - firewall
---

# 连接超时通常由VPS防火墙端口未放行导致

当客户端连接VPS节点出现“超时”或“连接被重置”提示时，首要排查方向是VPS服务商后台的防火墙设置，需确认对应端口（常见如443）的TCP流量已放行。

- 依据：Gemini指出连接超时通常是VPS防火墙没开，需在服务商后台放行443端口TCP流量
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/vps搭完了现在不会用啊__e97950044f|vps搭完了现在不会用啊__e97950044f]]
