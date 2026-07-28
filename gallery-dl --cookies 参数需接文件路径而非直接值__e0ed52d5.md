---
title: "gallery-dl --cookies 参数需接文件路径而非直接值"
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

# gallery-dl --cookies 参数需接文件路径而非直接值

`--cookies` 后应跟 cookie 文件的路径（如 `C:\Users\六时夜\Desktop\cookies.txt`），不是直接粘贴 cookie 字符串。直接传字符串会被当作文件名尝试打开，导致 FileNotFoundError。

- 依据：用户 13 报错及 Claude 14 的纠正说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
