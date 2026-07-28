---
title: "gallery-dl 代理配置方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - tool
  - gallery-dl
  - proxy
  - needs-verification
---

# gallery-dl 代理配置方法

当 gallery-dl 因代理连接中断时，可通过 `--proxy "http://127.0.0.1:<端口>"` 指定代理端口，或将代理写入 config.json 的 extractor 配置中避免每次手动添加。常见本地代理端口为 7890 或 1080。

- 依据：用户 21 的 ConnectionAbortedError 报错及 Claude 22 的代理解决方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
