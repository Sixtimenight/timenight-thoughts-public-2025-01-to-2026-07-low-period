---
title: "Playwright 全页截图可用于验证内容是否被裁切"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/古生物派系文革大字报海报__165377be-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/古生物派系文革大字报海报__165377be-7|古生物派系文革大字报海报__165377be-7]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - playwright
  - 截图验证
  - 自动化测试
---

# Playwright 全页截图可用于验证内容是否被裁切

使用 Playwright 的 fullPage: true 截图，再通过 PIL/Pillow 检查输出图片尺寸，可以确认渲染内容是否超出视口或被裁剪。

- 依据：原文通过 fullPage 截图后检查尺寸为 (1080,1350) 来确认内容没有被裁掉
- 来源：[[10-思考/AI对话归档/10-对话/Claude/古生物派系文革大字报海报__165377be-7|古生物派系文革大字报海报__165377be-7]]
