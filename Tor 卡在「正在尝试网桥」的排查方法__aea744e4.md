---
title: "Tor 卡在「正在尝试网桥」的排查方法"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - tor
  - troubleshooting
  - bridge-connection
---

# Tor 卡在「正在尝试网桥」的排查方法

卡在 Connecting to a bridge 通常因桥不可用、网络阻断可插拔传输、选错传输类型或 DNS/代理冲突。快速排查：① 优先换 obfs4 桥（80% 的卡死是 snowflake 导致）；② 从 Tor 官方重新获取最新 obfs4 桥；③ 检查系统时间与 DNS 设置。

- 依据：对话中 ChatGPT 6 对桥连接卡死问题的分析与解决步骤。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]
