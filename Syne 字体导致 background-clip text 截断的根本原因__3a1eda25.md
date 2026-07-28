---
title: "Syne 字体导致 background-clip:text 截断的根本原因"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/你可得了吧，真正原因是 __ font-family_ 'Syne', sans-serif;这个代码，他搞的字体出来之后就截断了__9a163e632b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/你可得了吧，真正原因是 __ font-family_ 'Syne', sans-serif;这个代码，他搞的字体出来之后就截断了__9a163e632b|你可得了吧，真正原因是 __ font-family_ 'Syne', sans-serif;这个代码，他搞的字体出来之后就截断了__9a163e632b]]"
source_range: "lines 1-72"
tags:
  - ai-chat
  - css
  - font-metrics
  - background-clip
  - needs-verification
---

# Syne 字体导致 background-clip:text 截断的根本原因

Syne 字体某些字母（如 g）的矢量路径超出了其官方降部边界，而 background-clip:text 严格按字体边界框裁剪，导致超出部分被截断。这不是 padding/margin/盒模型能解决的。

- 依据：Gemini 对话中解释：Syne 字体字母尾巴超出官方降部边界，background-clip:text 按官方边界框裁剪导致截断。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/你可得了吧，真正原因是 __ font-family_ 'Syne', sans-serif;这个代码，他搞的字体出来之后就截断了__9a163e632b|你可得了吧，真正原因是 __ font-family_ 'Syne', sans-serif;这个代码，他搞的字体出来之后就截断了__9a163e632b]]
