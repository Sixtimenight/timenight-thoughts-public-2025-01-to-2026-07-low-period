---
title: "overflow:hidden 下 scrollHeight 可能等于 body 固定高度而非实际内容高度"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/古生物派系文革大字报海报__165377be-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/古生物派系文革大字报海报__165377be-7|古生物派系文革大字报海报__165377be-7]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - javascript
  - 浏览器渲染
  - 调试
---

# overflow:hidden 下 scrollHeight 可能等于 body 固定高度而非实际内容高度

当 body 设置了固定 height 且 overflow:hidden 时，document.body.scrollHeight 可能返回 body 元素自身的高度值，而非内容的实际溢出尺寸，因此无法仅凭 scrollHeight 判断内容是否被裁切，需结合全页截图或图片尺寸对比来确认。

- 依据：原文中 scrollHeight 返回 1350 与 body 固定高度一致，但无法确定是内容恰好填满还是被裁剪后报告的值
- 来源：[[10-思考/AI对话归档/10-对话/Claude/古生物派系文革大字报海报__165377be-7|古生物派系文革大字报海报__165377be-7]]
