---
title: "渐变文字在 Webkit 中被截断的根本原因是下沉字母超出了背景区域"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/没有解决__4d14af6857.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/没有解决__4d14af6857|没有解决__4d14af6857]]"
source_range: "lines 1-62"
tags:
  - ai-chat
---

# 渐变文字在 Webkit 中被截断的根本原因是下沉字母超出了背景区域

`-webkit-background-clip: text` 仅在元素背景区域内生效。当字母如 'g' 的尾巴超出元素边界时，溢出部分因没有背景色而被直接削掉，导致截断。

- 依据：Gemini 2 解释渐变文字截断的根本原因
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/没有解决__4d14af6857|没有解决__4d14af6857]]
