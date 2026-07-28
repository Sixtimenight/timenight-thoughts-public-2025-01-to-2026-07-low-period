---
title: "RackNerd 1vCPU/2GB RAM VPS可跑OpenClaw但仅限API模式"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Racknerd VPS运行OpenClaw可行性__d93d0b30-5.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Racknerd VPS运行OpenClaw可行性__d93d0b30-5|Racknerd VPS运行OpenClaw可行性__d93d0b30-5]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - openclaw
  - vps
  - racknerd
  - needs-verification
---

# RackNerd 1vCPU/2GB RAM VPS可跑OpenClaw但仅限API模式

该VPS配置（1 vCPU、2GB RAM、30GB SSD）可以运行OpenClaw连接云端API（如Claude API），但无法承受浏览器自动化（headless browser automation）。若需通过X网页界面操作而非官方API，则内存会严重不足。

- 依据：对话中Claude明确指出2GB RAM VPS适合API-based usage，但跑browser automation会吃力；用户VPS为1 vCPU/2GB/30GB/$22.99/年。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Racknerd VPS运行OpenClaw可行性__d93d0b30-5|Racknerd VPS运行OpenClaw可行性__d93d0b30-5]]
