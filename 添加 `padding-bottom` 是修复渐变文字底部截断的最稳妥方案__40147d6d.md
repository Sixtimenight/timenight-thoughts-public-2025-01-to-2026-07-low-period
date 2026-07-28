---
title: "添加 `padding-bottom` 是修复渐变文字底部截断的最稳妥方案"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4|这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4]]"
source_range: "lines 1-67"
tags:
  - ai-chat
  - css
  - web-development
---

# 添加 `padding-bottom` 是修复渐变文字底部截断的最稳妥方案

增加底部内边距（如 `padding-bottom: 4px`）可以撑开背景渲染区域，确保渐变背景完全包裹文字底部。此方法能适应跨平台字体渲染差异，且不会大幅改变现有布局间距。

- 依据：Gemini 2 建议在 `.name` 类中添加 `padding-bottom: 4px` 以覆盖底部，并指出这是最稳妥的做法。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4|这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4]]
