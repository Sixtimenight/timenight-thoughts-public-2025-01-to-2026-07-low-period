---
title: "ConnectionAbortedError 10053 可通过 config.json 添加代理配置解决"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - gallery-dl
  - proxy
  - troubleshooting
  - needs-verification
---

# ConnectionAbortedError 10053 可通过 config.json 添加代理配置解决

下载过程中遇到 ConnectionAbortedError 10053（代理/VPN 连接中断）时，在 config.json 中添加 `"proxy": "本地代理端口"` 字段即可恢复下载。该问题与网络代理配置有关，而非 gallery-dl 本身的缺陷。

- 依据：对话摘要记载了此错误及通过 proxy 字段解决的方案。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
