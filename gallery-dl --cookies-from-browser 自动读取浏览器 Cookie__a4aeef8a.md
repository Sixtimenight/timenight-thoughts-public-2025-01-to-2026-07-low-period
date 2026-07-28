---
title: "gallery-dl --cookies-from-browser 自动读取浏览器 Cookie"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - tool
  - gallery-dl
  - needs-verification
---

# gallery-dl --cookies-from-browser 自动读取浏览器 Cookie

使用 `--cookies-from-browser chrome` 参数可让 gallery-dl 自动从 Chrome 读取 cookie，无需手动复制 session 值。这是推荐的首选方式，但 Windows 上可能因 DPAPI 加密解密失败而报错。

- 依据：Claude 12 与 Claude 16 的对话及用户 15 的 DPAPI 报错
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
