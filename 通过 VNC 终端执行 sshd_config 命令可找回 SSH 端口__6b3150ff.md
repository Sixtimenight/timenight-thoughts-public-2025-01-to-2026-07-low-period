---
title: "通过 VNC 终端执行 sshd_config 命令可找回 SSH 端口"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-13-消息12007-13007.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-13-消息12007-13007|主对话完整版-13-消息12007-13007]]"
source_range: "lines 21035-21184"
tags:
  - ai-chat
  - racknerd
  - ssh
  - vnc
  - troubleshooting
---

# 通过 VNC 终端执行 sshd_config 命令可找回 SSH 端口

当面板和邮件均无法找到端口时，可通过 VNC 登录服务器，执行 `cat /etc/ssh/sshd_config | grep Port` 精准查询当前端口。

- 依据：消息12773中方法3的命令行查询方案
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-13-消息12007-13007|主对话完整版-13-消息12007-13007]]
