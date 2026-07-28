---
title: "obfs4 桥必须单行粘贴，不能换行或断行"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - tor
  - obfs4
  - troubleshooting
---

# obfs4 桥必须单行粘贴，不能换行或断行

obfs4 桥配置字符串必须是完整的一行，不能有换行、前后空格或被编辑器自动折行。格式为：obfs4 <ip>:<port> <fingerprint> cert=<base64> iat-mode=0。粘贴后点击 Connect 即可。

- 依据：ChatGPT 10 指出桥格式不完整/有断行是 '网桥设置未能成功应用' 的最常见原因，并强调必须单行无断行。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Tor 网桥负载均衡__24c1632c2f|Tor 网桥负载均衡__24c1632c2f]]
