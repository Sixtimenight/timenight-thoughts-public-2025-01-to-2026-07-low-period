---
title: "gallery-dl 通过 config.json 设置 Cookie"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - tool
  - gallery-dl
  - fantia
  - needs-verification
---

# gallery-dl 通过 config.json 设置 Cookie

在 `C:\Users\<用户名>\gallery-dl\config.json` 中写入 fantia 提取器的 cookie 配置，之后运行 `gallery-dl` 时会自动读取，无需每次手动指定。配置结构为 `extractor.fantia.cookies._session_id` 对应你的 session 值。

- 依据：用户 19 提供的 config.json 片段及 Claude 18 的说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
