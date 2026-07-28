---
title: "高权限 AI 代理的安全沙盒建议"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104|Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104]]"
source_range: "lines 1-48"
tags:
  - ai-chat
  - security
  - sandbox
---

# 高权限 AI 代理的安全沙盒建议

OpenClaw 拥有较高的系统执行权限（可自主写代码、运行终端命令），存在误操作风险。建议：不要赋予其对 C/D 盘的全局读写权限；WSL 部署时通过修改 `wsl.conf` 禁用对 Windows 宿主机磁盘的自动挂载，或划定专用沙盒文件夹。

- 依据：对话中 Gemini 强调 OpenClaw 权限过高，建议通过 wsl.conf 限制对 /mnt/c 和 /mnt/d 的访问
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104|Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104]]
