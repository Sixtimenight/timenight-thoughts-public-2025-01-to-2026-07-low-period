---
title: "VNC 可作为 SSH 端口未知时的替代访问方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]"
source_range: "lines 1201-1350"
tags:
  - ai-chat
  - remote-access
  - troubleshooting
---

# VNC 可作为 SSH 端口未知时的替代访问方案

当无法直接获取 SSH 端口时，通过 NerdVM 面板的 VNC 选项可以直接进入 root 命令行终端，绕过 SSH 连接需求。VNC 提供的是图形化终端访问，等同于直接操作控制台。

- 依据：Claude 建议用 VNC 替代 SSH 访问，理由是 SSH 端口未显示但系统默认有 SSH 服务
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]
