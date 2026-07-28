---
title: "二维码大小由外层容器 CSS 宽高控制"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/那这个二维码怎么调大__1cf4fd265e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/那这个二维码怎么调大__1cf4fd265e|那这个二维码怎么调大__1cf4fd265e]]"
source_range: "lines 1-69"
tags:
  - ai-chat
  - css
  - qr-code
  - layout
---

# 二维码大小由外层容器 CSS 宽高控制

二维码图片本身设置 `width: 100%; height: 100%`，会自适应外层容器。因此调整二维码尺寸只需修改外层 `.qr-frame` 类的 `width` 和 `height`，无需改动图片本身。

- 依据：Gemini 回复指出二维码大小由 `.qr-frame` 的宽高决定，内部图片用百分比撑满容器
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/那这个二维码怎么调大__1cf4fd265e|那这个二维码怎么调大__1cf4fd265e]]
