---
title: "Blink 引擎中 background-clip: text 会裁剪文字下沉部分"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/两个都不是原因，并且-webkit-background-clip_ text也不是生效的代码__db54784162.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/两个都不是原因，并且-webkit-background-clip_ text也不是生效的代码__db54784162|两个都不是原因，并且-webkit-background-clip_ text也不是生效的代码__db54784162]]"
source_range: "lines 1-68"
tags:
  - ai-chat
  - css
  - rendering-bug
  - browser-compatibility
  - needs-verification
---

# Blink 引擎中 background-clip: text 会裁剪文字下沉部分

在 Chrome/Edge（Blink 渲染引擎）中，标准的 `background-clip: text` 采用严格的行框（Line Box）边界裁剪，会切掉超出文本框的字母尾巴（如 g、y、p 的下沉部分）。而带 `-webkit-` 前缀的版本基于文字实际墨迹（Ink Bounds / Glyph Shape）裁剪，不会截断下沉部分。当两者同时存在时，标准语法覆盖前缀版本，导致前缀版本失效。

- 依据：Gemini 对话中通过截图指出 `-webkit-background-clip: text` 被划掉，标准 `background-clip: text` 覆盖它，导致文字下沉部分被截断
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/两个都不是原因，并且-webkit-background-clip_ text也不是生效的代码__db54784162|两个都不是原因，并且-webkit-background-clip_ text也不是生效的代码__db54784162]]
