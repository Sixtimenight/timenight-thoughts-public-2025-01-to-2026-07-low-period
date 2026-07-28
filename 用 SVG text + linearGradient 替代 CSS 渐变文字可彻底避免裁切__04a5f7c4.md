---
title: "用 SVG <text> + <linearGradient> 替代 CSS 渐变文字可彻底避免裁切"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]"
source_range: "lines 901-1074"
tags:
  - ai-chat
  - svg
  - css
  - gradient
  - font-rendering
---

# 用 SVG <text> + <linearGradient> 替代 CSS 渐变文字可彻底避免裁切

将名字从 CSS 渐变文字改为 SVG `<text>` 元素配合 `<linearGradient>` 渲染，可以完全绕开 `-webkit-background-clip` 的裁切机制。SVG 文字渲染是矢量的，不存在盒子裁切问题，渐变效果完全保留，且不会截字。

- 依据：Claude 28 提出用 SVG text + linearGradient 渲染名字，彻底解决 webkit-background-clip 裁切问题，代码已生成并保存
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]
