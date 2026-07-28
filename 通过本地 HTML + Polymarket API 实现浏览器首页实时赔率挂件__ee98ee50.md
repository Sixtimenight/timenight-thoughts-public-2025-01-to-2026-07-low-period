---
title: "通过本地 HTML + Polymarket API 实现浏览器首页实时赔率挂件"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Polymarket成立年份__d04bb3d985.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Polymarket成立年份__d04bb3d985|Polymarket成立年份__d04bb3d985]]"
source_range: "lines 1-171"
tags:
  - ai-chat
  - technical
---

# 通过本地 HTML + Polymarket API 实现浏览器首页实时赔率挂件

一种中级方案是创建本地 HTML 文件，调用 `https://gamma-api.polymarket.com/markets` 获取赔率，用 JavaScript 每 60 秒自动刷新，并将热门市场的 YES/NO 价格渲染到页面上。保存为 `polymarket.html` 后可设为主页或固定标签页。

- 依据：ChatGPT 在方式 2 中提供了完整的 HTML/JS 代码示例，使用 fetch 调用 Polymarket Gamma API 并 setInterval 每分钟刷新。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Polymarket成立年份__d04bb3d985|Polymarket成立年份__d04bb3d985]]
