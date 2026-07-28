---
title: "-webkit-background-clip: text 会裁切字形底部 descender"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]"
source_range: "lines 901-1074"
tags:
  - ai-chat
  - css
  - webgl
  - font-rendering
---

# -webkit-background-clip: text 会裁切字形底部 descender

当使用 `-webkit-background-clip: text` 配合渐变色时，浏览器的裁切盒子可能把字形底部（descender，如 g/y/p 的下延部分）截掉。根本原因是 Syne 字体字形较高，`line-height: 1` 时没有足够空间容纳 descender。增加 `line-height` 和 `padding-bottom` 可以缓解，但不一定彻底解决。

- 依据：Syne 字体字形高，line-height:1 时 descender 被 -webkit-background-clip 裁切区域截掉；增加 line-height:1.25 和 padding-bottom:4px 后仍有问题
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]
