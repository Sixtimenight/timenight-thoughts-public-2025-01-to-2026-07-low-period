---
title: "微信 WebView 代理问题源于其「超级 App」架构"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/怎么回事__34c8f3d7-c.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/怎么回事__34c8f3d7-c|怎么回事__34c8f3d7-c]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - wechat
  - architecture
  - software-design
---

# 微信 WebView 代理问题源于其「超级 App」架构

微信将支付、小程序、WebView、企业工具等模块集成在一个 App 中，每个模块的网络栈实现不同，导致 WebView 进程游离于系统代理和 TUN 之外。相比之下，QQ 因未试图成为超级 App，网络行为更规范，对代理更友好。但微信的用户黏性来自社交网络效应而非技术优势。

- 依据：用户吐槽微信漏洞多不如 QQ，Claude 解释微信问题根源是功能膨胀带来的架构债，而 QQ 更干净但用户黏性来自社交网络效应
- 来源：[[10-思考/AI对话归档/10-对话/Claude/怎么回事__34c8f3d7-c|怎么回事__34c8f3d7-c]]
