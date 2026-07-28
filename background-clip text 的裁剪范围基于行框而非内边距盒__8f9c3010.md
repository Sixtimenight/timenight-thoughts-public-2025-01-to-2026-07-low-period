---
title: "background-clip:text 的裁剪范围基于行框而非内边距盒"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d|和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d]]"
source_range: "lines 1-63"
tags:
  - ai-chat
  - css
  - background-clip
  - line-height
  - rendering
---

# background-clip:text 的裁剪范围基于行框而非内边距盒

当使用 `-webkit-background-clip: text` 时，渐变背景的遮罩范围严格绑定于文字的「行框（Line Box）」，而非元素的整体盒子（Padding Box）。若 `line-height` 被设为固定小值（如 `1`），行框高度被压缩，超出该行框的文字部分（如字母 g 的降部）即使画在了 padding 区域，浏览器也不会把背景渲染到行框之外，导致视觉截断。

- 依据：Gemini 解释：`-webkit-background-clip: text` 基于行框生成遮罩，`line-height: 1` 将行框限制在 38px，超出部分浏览器认为无文字而拒绝渲染背景。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d|和padding-bottom也没有关系，那个不管拉多大下面都是截断的__13573b545d]]
