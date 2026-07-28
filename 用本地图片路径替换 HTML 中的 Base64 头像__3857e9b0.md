---
title: "用本地图片路径替换 HTML 中的 Base64 头像"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/我现在在编辑背面。请问这个头像怎么换？__d9461ce443.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/我现在在编辑背面。请问这个头像怎么换？__d9461ce443|我现在在编辑背面。请问这个头像怎么换？__d9461ce443]]"
source_range: "lines 1-66"
tags:
  - ai-chat
  - html
  - base64
---

# 用本地图片路径替换 HTML 中的 Base64 头像

要将内嵌在 HTML 中的 Base64 头像替换为普通图片，只需找到 `src=""` 中的长字符串并删除，替换为本地文件名（如 `new-avatar.jpg`）或网络图片 URL 即可。这要求图片文件与 HTML 文件在同一目录下。

- 依据：Gemini 回复中方法一的说明
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/我现在在编辑背面。请问这个头像怎么换？__d9461ce443|我现在在编辑背面。请问这个头像怎么换？__d9461ce443]]
