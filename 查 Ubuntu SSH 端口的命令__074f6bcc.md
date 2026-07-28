---
title: "查 Ubuntu SSH 端口的命令"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-13-消息12007-13007.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-13-消息12007-13007|主对话完整版-13-消息12007-13007]]"
source_range: "lines 21335-21484"
tags:
  - ai-chat
  - ubuntu
  - ssh
  - terminal
  - diagnostics
---

# 查 Ubuntu SSH 端口的命令

在 Ubuntu 终端中执行 `grep Port /etc/ssh/sshd_config` 或 `ss -tulnp | grep sshd` 即可查看 SSH 服务监听端口（默认 22，可能被修改）。查到端口后即可用 Termius 等 SSH 客户端直接连接。

- 依据：消息 12781 和 12783 中给出的命令
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-13-消息12007-13007|主对话完整版-13-消息12007-13007]]
