---
title: "`line-height: 1` 与 `-webkit-background-clip: text` 组合会导致文字底部被截断"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4|这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4]]"
source_range: "lines 1-67"
tags:
  - ai-chat
  - css
  - web-development
---

# `line-height: 1` 与 `-webkit-background-clip: text` 组合会导致文字底部被截断

使用 `-webkit-background-clip: text` 时背景渲染范围受限于内容盒子。当 `line-height: 1` 时，紧凑字体的下半部分会超出分配的行高盒子，导致该区域无背景色覆盖，看起来就像被切掉。

- 依据：Gemini 2 分析了 `.name` 类中 `line-height: 1` 和 `-webkit-background-clip: text` 的冲突导致底部截断。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4|这里面不知道为什么，这个文字的下半部分被切掉了，你看一下源代码__b4c1c44cd4]]
