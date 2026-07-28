---
title: "Syne 字体需要比默认更大的 line-height 才能完整显示"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]"
source_range: "lines 901-1074"
tags:
  - ai-chat
  - typography
  - css
  - font
---

# Syne 字体需要比默认更大的 line-height 才能完整显示

Syne 字体的字形较高，在 `line-height: 1` 的紧凑设置下，descender 区域会被裁切。需要将 `line-height` 放宽至 `1.25` 并额外添加 `padding-bottom` 给文字块留出呼吸空间，才能避免底部被截。

- 依据：Syne 字形高导致 line-height:1 时 descender 被截，改为 line-height:1.25 并加 padding-bottom:4px
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]
