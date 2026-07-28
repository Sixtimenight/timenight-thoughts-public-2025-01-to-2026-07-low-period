---
title: "Windows 下 --cookies-from-browser 失败时，手动 config.json 是可靠替代方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - gallery-dl
  - windows
  - cookies
  - needs-verification
---

# Windows 下 --cookies-from-browser 失败时，手动 config.json 是可靠替代方案

在 Windows 上使用 `gallery-dl --cookies-from-browser chrome` 可能因 DPAPI 解密报错而失败。替代方案是手动创建 `C:\Users\{用户名}\gallery-dl\config.json`，将 `_session_id` cookie 值硬编码到 `extractor.fantia.cookies` 字段中，然后直接运行下载命令即可绕过该问题。

- 依据：对话摘要提到该方法解决了 DPAPI 解密错误，实际配置路径为 `C:\Users\六时夜\gallery-dl\config.json`。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
