---
title: "gallery-dl 会自动重写 cookies.txt 文件导致认证丢失"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - gallery-dl
  - cookies
  - side-effect
  - workaround
---

# gallery-dl 会自动重写 cookies.txt 文件导致认证丢失

gallery-dl 在运行过程中会自动刷新 cookies 并覆写传入的 cookies 文件。如果传入的文件中包含关键的 session_id，刷新过程可能将其覆盖或丢失。解决方案是指向一个独立的、仅包含必要 session cookie 的最小文件，避免被 gallery-dl 的自动刷新机制破坏。

- 依据：Claude 总结中明确指出 gallery-dl 自动重写 cookies.txt 并覆盖 session_id，最终方案是用独立的最小文件。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]
