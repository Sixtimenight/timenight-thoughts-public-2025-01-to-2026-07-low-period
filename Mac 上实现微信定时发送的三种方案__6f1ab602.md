---
title: "Mac 上实现微信定时发送的三种方案"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-26-消息25014-26014.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-26-消息25014-26014|主对话完整版-26-消息25014-26014]]"
source_range: "lines 501-800"
tags:
  - ai-chat
  - Mac
  - 微信
  - 定时发送
  - AppleScript
  - 自动化
---

# Mac 上实现微信定时发送的三种方案

Mac 比 iOS 更强，可实现真正后台定时发微信：①Automator+日历+AppleScript（免费原生，用 AppleScript 控制微信窗口自动激活、搜好友、粘贴、发送）；②微信小助手 WeChatPlugin-MacOS（GitHub 开源，有界面支持重复任务，但大版本更新可能要重装）；③cron+AppleScript（纯后台全自动，Mac 需一直开机）。前提：Mac 开机、微信在线。

- 依据：消息 25049 给出三种 Mac 方案，从简单到后台全覆盖。
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-26-消息25014-26014|主对话完整版-26-消息25014-26014]]
