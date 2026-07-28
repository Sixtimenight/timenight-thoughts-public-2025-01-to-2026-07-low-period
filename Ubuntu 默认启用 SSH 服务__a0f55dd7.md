---
title: "Ubuntu 默认启用 SSH 服务"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]"
source_range: "lines 1201-1350"
tags:
  - ai-chat
  - linux
  - ssh
---

# Ubuntu 默认启用 SSH 服务

Ubuntu 系统默认安装并启用 SSH 服务，即使端口被修改或防火墙规则隐藏了 22 端口，服务本身仍然存在，只是需要通过其他方式（如 VNC）确认实际端口。

- 依据：Claude 表示 Ubuntu 不可能没有 SSH，推测是之前搭建 VLESS 时修改过端口或防火墙封了 22 端口
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]
