---
title: "Playwright 安装 Chromium 遇 TLS 错误需设代理"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Twitter批量关注的PowerShell方案__09a16c6f-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Twitter批量关注的PowerShell方案__09a16c6f-9|Twitter批量关注的PowerShell方案__09a16c6f-9]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - troubleshooting
  - playwright
  - proxy
  - network
---

# Playwright 安装 Chromium 遇 TLS 错误需设代理

`npx playwright install chromium` 报错 `Client network socket disconnected before secure TLS connection`，通常是因为 cdn.playwright.dev 被墙。解决方法是在 PowerShell 中先设置代理环境变量再执行安装：`$env:HTTPS_PROXY = "http://127.0.0.1:7897"` 和 `$env:HTTP_PROXY = "http://127.0.0.1:7897"`，端口号需替换为 Clash Verge 实际混合端口。

- 依据：用户7安装chromium报TLS断开，Claude8建议设HTTPS_PROXY/HTTP_PROXY代理
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Twitter批量关注的PowerShell方案__09a16c6f-9|Twitter批量关注的PowerShell方案__09a16c6f-9]]
