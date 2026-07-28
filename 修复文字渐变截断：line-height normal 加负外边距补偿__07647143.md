---
title: "修复文字渐变截断：line-height:normal 加负外边距补偿"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d|和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d]]"
source_range: "lines 1-63"
tags:
  - ai-chat
  - css
  - fix
  - line-height
  - margin-bottom
---

# 修复文字渐变截断：line-height:normal 加负外边距补偿

要解决 `background-clip: text` 下的文字截断问题，应将 `line-height` 改为 `normal` 使行框自然包裹字母降部，再通过负的 `margin-bottom`（如 `-6px`）吸回多余高度，避免破坏下方元素的布局间距。

- 依据：Gemini 提供的最终方案：将 line-height 改为 normal 并添加 margin-bottom: -6px，使行框变高从而覆盖字母底部，同时用负外边距防止下方标签被挤远。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d|和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d]]
