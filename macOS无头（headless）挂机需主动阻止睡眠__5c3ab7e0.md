---
title: "macOS无头（headless）挂机需主动阻止睡眠"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/Mac挂机比Windows简单稳定__682c00e0-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/Mac挂机比Windows简单稳定__682c00e0-1|Mac挂机比Windows简单稳定__682c00e0-1]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - macos
  - sleep-prevention
  - headless
---

# macOS无头（headless）挂机需主动阻止睡眠

Mac台式机作为24/7服务器时，需通过系统设置（节能→永不睡眠）、终端命令`sudo pmset -c sleep 0`、Amphetamine/caffeinate工具或HDMI Dummy Plug（假显示器）来防止睡眠和显示器关闭导致的休眠。配合Screen Sharing或Tailscale远程访问，可实现稳定长期运行。

- 依据：Grok 10给出了Mac headless设置的完整步骤，包括pmset命令和防睡眠工具；书签列表中也包含大量macOS防睡眠指南链接。
- 来源：[[10-思考/AI对话归档/10-对话/Grok/Mac挂机比Windows简单稳定__682c00e0-1|Mac挂机比Windows简单稳定__682c00e0-1]]
