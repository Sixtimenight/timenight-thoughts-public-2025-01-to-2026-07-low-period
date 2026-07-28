---
title: "用 Get-PSDrive C 快速检查 C 盘剩余空间"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - powershell
  - disk-space
---

# 用 Get-PSDrive C 快速检查 C 盘剩余空间

在 PowerShell 中运行 Get-PSDrive C | Select-Object Used, Free 可获取 C 盘已用和剩余字节数，将 Free 值除以 1GB 即可得到剩余 GB 数。也可用文件资源管理器直接查看。

- 依据：Claude 16 提供了 Get-PSDrive C 命令及换算方法。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]
