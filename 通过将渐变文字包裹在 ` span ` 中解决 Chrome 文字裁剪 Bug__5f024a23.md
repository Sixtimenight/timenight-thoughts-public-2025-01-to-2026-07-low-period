---
title: "通过将渐变文字包裹在 `<span>` 中解决 Chrome 文字裁剪 Bug"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/不行，两个代码是一样的效果__deb32a595b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/不行，两个代码是一样的效果__deb32a595b|不行，两个代码是一样的效果__deb32a595b]]"
source_range: "lines 1-84"
tags:
  - ai-chat
  - css
  - frontend
  - html
---

# 通过将渐变文字包裹在 `<span>` 中解决 Chrome 文字裁剪 Bug

将带有渐变的文字从块级/Flex 容器中剥离，使用 `<span>` 包裹使其成为行内元素。外层 `<div>` 保留 Flex 布局占位，内层 `<span>` 承载渐变和 `padding` 样式，这样浏览器的渲染引擎就能正确识别并撑大遮罩层。

- 依据：Gemini 提供的终极解决方案：修改 HTML 加 `<span>`，将样式转移到 `.name span` 上。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/不行，两个代码是一样的效果__deb32a595b|不行，两个代码是一样的效果__deb32a595b]]
