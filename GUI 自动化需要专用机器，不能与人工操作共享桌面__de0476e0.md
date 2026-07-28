---
title: "GUI 自动化需要专用机器，不能与人工操作共享桌面"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 451-750"
tags:
  - ai-chat
  - infrastructure
---

# GUI 自动化需要专用机器，不能与人工操作共享桌面

当 GUI 自动化正在操作时，前台桌面不应由人同时操作，因为程序需要激活窗口、控制键盘焦点、移动点击鼠标、读取当前界面。远程桌面如果最小化、锁屏或断开会话，部分自动化也会失效。最稳妥方案是专门开一台 Windows 云主机或本地虚拟机，远程桌面仅观看。

- 依据：untrusted_transcript 中 Claude 6 明确指出 pywinauto 依赖活动桌面和聚焦窗口，并建议使用专用虚拟机
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
