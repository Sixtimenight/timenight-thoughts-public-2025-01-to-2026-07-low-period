---
title: "SVG线性渐变解决CSS背景裁剪问题"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - html
  - svg
  - css
  - print-design
---

# SVG线性渐变解决CSS背景裁剪问题

名片背面渐变文本"Sixtimenight"底部被裁剪，尝试line-height、padding-bottom和字体变更均无效。最终方案是用SVG `<text>` 元素配合 `<linearGradient>` 替代CSS `-webkit-background-clip: text`，完全绕过浏览器裁剪行为。两面名片均输出为自包含HTML文件，所有图片嵌入为base64，适合浏览器直接打印。

- 依据：会话中反复出现渐变文本裁剪的技术问题，最终通过SVG linearGradient方案解决
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]
