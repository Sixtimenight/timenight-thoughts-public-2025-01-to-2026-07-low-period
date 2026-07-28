---
title: "Chrome 中 `-webkit-background-clip: text` 在块级/Flex 元素上忽略 padding 的渲染 Bug"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/不行，两个代码是一样的效果__deb32a595b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/不行，两个代码是一样的效果__deb32a595b|不行，两个代码是一样的效果__deb32a595b]]"
source_range: "lines 1-84"
tags:
  - ai-chat
  - css
  - chrome-bug
  - frontend
---

# Chrome 中 `-webkit-background-clip: text` 在块级/Flex 元素上忽略 padding 的渲染 Bug

当 `-webkit-background-clip: text` 作用于块级元素或 Flex 子项时，Chrome 的文字遮罩算法会严格按照字体内部度量标准生成遮罩，完全无视 CSS 中的 padding 或外延高度。这导致背景无法在文字底部显示，形成了所谓的残缺遮罩。

- 依据：用户反馈 padding 无效，Gemini 指出这是 Chrome (Blink 渲染引擎) 底层 Bug，遮罩层被截断。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/不行，两个代码是一样的效果__deb32a595b|不行，两个代码是一样的效果__deb32a595b]]
