---
title: "通过 padding-bottom 和负 margin-bottom 修复渐变文字截断"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/没有解决__4d14af6857.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/没有解决__4d14af6857|没有解决__4d14af6857]]"
source_range: "lines 1-62"
tags:
  - ai-chat
---

# 通过 padding-bottom 和负 margin-bottom 修复渐变文字截断

强行撑大背景区域（`padding-bottom`）以覆盖下沉字母的尾巴，再用等量负边距（`margin-bottom`）将排版位置拉回，从而在不破坏下方元素布局的前提下修复截断。

- 依据：Gemini 2 提供的 CSS 修复方案及原理说明
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/没有解决__4d14af6857|没有解决__4d14af6857]]
