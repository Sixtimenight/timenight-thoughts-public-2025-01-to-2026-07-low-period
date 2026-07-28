---
title: "DApp 白屏通常是前端 JS 资源加载失败"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OneKey钱包连接HTTPS限制问题__c2a8a1c1-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OneKey钱包连接HTTPS限制问题__c2a8a1c1-d|OneKey钱包连接HTTPS限制问题__c2a8a1c1-d]]"
source_range: "lines 1-116"
tags:
  - ai-chat
  - troubleshooting
  - frontend
  - dapp
---

# DApp 白屏通常是前端 JS 资源加载失败

DApp 页面白屏多因代理/CDN 不稳定导致 JS bundle 未能加载。排查应先看 F12 → Console 和 Network 标签：红色报错、blocked 请求、CORS error、pending/failed 资源加载分别指向不同方向（代码错误、代理拦截、DNS 或连接问题）。

- 依据：Claude 将桌面白屏归因为代理对 CDN 节点不稳定，并给出 F12 开发者工具的分步排查路径。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OneKey钱包连接HTTPS限制问题__c2a8a1c1-d|OneKey钱包连接HTTPS限制问题__c2a8a1c1-d]]
