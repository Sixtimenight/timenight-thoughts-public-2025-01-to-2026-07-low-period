---
title: "使用 PowerShell 命令瞬间弹出管理员窗口"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/右键的不是管理员状态__2e2f77589e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/右键的不是管理员状态__2e2f77589e|右键的不是管理员状态__2e2f77589e]]"
source_range: "lines 1-81"
tags:
  - ai-chat
  - powershell
  - admin
  - shortcut
---

# 使用 PowerShell 命令瞬间弹出管理员窗口

在当前路径的普通权限 PowerShell 中执行 start-process powershell -verb runas，可立即弹出一个同路径的管理员权限 PowerShell 窗口。这是一种临时曲线救国的方法，适用于已打开普通窗口但需要管理员权限的场景。

- 依据：对话片段
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/右键的不是管理员状态__2e2f77589e|右键的不是管理员状态__2e2f77589e]]
