---
title: "OpenClaw 的架构核心是 Skills 系统和 Gateway"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - openclaw
  - architecture
---

# OpenClaw 的架构核心是 Skills 系统和 Gateway

OpenClaw 通过 Gateway 连接 LLM 与工具，Skills 以目录形式存储（含 SKILL.md 元数据和工具使用说明），可全局/工作区安装，工作区 Skills 优先。内置 100+ 预置 Skills，支持浏览器、文件系统、生产力工具和自动化平台扩展。心跳调度器支持后台定时任务。

- 依据：对话中搜索结果及 OpenClaw 文档摘要
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]
