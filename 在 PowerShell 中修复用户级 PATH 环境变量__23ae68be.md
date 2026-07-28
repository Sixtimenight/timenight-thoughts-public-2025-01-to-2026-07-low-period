---
title: "在 PowerShell 中修复用户级 PATH 环境变量"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/PS D___ irm https___claude.ai_install.ps1 _ iex Setting up Claude Code... ✔ Clau__5da5cd7378.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/PS D___ irm https___claude.ai_install.ps1 _ iex Setting up Claude Code... ✔ Clau__5da5cd7378|PS D___ irm https___claude.ai_install.ps1 _ iex Setting up Claude Code... ✔ Clau__5da5cd7378]]"
source_range: "lines 1-96"
tags:
  - ai-chat
  - windows
  - powershell
  - devops
---

# 在 PowerShell 中修复用户级 PATH 环境变量

当通过脚本安装 CLI 工具后，若系统找不到该命令，通常是因为安装路径未加入 PATH。可以通过 PowerShell 命令将用户级路径追加到 PATH 中，修改后需重启终端才能生效。

- 依据：Transcript mentions the installation path C:\Users\六时夜\.local\bin is not in PATH and provides a PowerShell command to fix it.
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/PS D___ irm https___claude.ai_install.ps1 _ iex Setting up Claude Code... ✔ Clau__5da5cd7378|PS D___ irm https___claude.ai_install.ps1 _ iex Setting up Claude Code... ✔ Clau__5da5cd7378]]
