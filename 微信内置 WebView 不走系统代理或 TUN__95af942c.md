---
title: "微信内置 WebView 不走系统代理或 TUN"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/怎么回事__34c8f3d7-c.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/怎么回事__34c8f3d7-c|怎么回事__34c8f3d7-c]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - wechat
  - proxy
  - webview
  - troubleshooting
---

# 微信内置 WebView 不走系统代理或 TUN

微信 PC 端的 WebView 进程（WeChatAppEx.exe 等）默认绕过系统代理和 TUN 虚拟网卡，是典型的代理黑洞。通过微信内链接跳转外部应用（如 Notion 客户端）时，WebView 的 DNS 请求失败会导致整个跳转链中断。根治方案：在 Clash Verge TUN 配置中开启 strict_route 强制所有进程走 TUN；或更省心的方式是用系统浏览器打开链接再跳转客户端。

- 依据：用户反馈微信端 Notion 网页重定向到客户端失败，Claude 指出微信 WebView 不走系统代理是根本原因，客户端直接打开则正常
- 来源：[[10-思考/AI对话归档/10-对话/Claude/怎么回事__34c8f3d7-c|怎么回事__34c8f3d7-c]]
