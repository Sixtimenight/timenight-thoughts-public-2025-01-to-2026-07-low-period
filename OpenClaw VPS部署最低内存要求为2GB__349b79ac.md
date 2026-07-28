---
title: "OpenClaw VPS部署最低内存要求为2GB"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Racknerd VPS运行OpenClaw可行性__d93d0b30-5.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Racknerd VPS运行OpenClaw可行性__d93d0b30-5|Racknerd VPS运行OpenClaw可行性__d93d0b30-5]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - openclaw
  - vps
  - hardware-requirements
  - needs-verification
---

# OpenClaw VPS部署最低内存要求为2GB

OpenClaw框架本身仅需512MB RAM，但实际运行中Node.js的V8引擎在活跃任务下极易超出1GB。多个来源一致确认2GB RAM是绝对最低线，4GB才适合生产环境。低于2GB会在onboarding或gateway启动时崩溃。

- 依据：对话中Claude引用多个来源（boostedhost.com、weex.com、openclawai.io）均确认2GB RAM为最低要求，1GB仅能勉强启动但无法完成实际任务。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Racknerd VPS运行OpenClaw可行性__d93d0b30-5|Racknerd VPS运行OpenClaw可行性__d93d0b30-5]]
