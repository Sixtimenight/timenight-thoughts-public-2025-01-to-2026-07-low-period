---
title: "Tor 桥配置失败时先清除 tor 缓存目录"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - tor
  - windows
  - cache-clear
---

# Tor 桥配置失败时先清除 tor 缓存目录

当 Tor 无法保存新桥配置时，完全退出 Tor Browser 后删除 C:\Users\<用户名>\AppData\Roaming\tor\ 目录（Windows），然后重启 Tor 重新输入桥。该目录是 Tor 的网络缓存和配置存储，损坏会导致桥设置无法持久化。

- 依据：ChatGPT 8 和 ChatGPT 10 均要求先删除该目录再重新输入桥，以解决保存失败问题。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]
