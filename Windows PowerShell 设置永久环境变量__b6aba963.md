---
title: "Windows PowerShell 设置永久环境变量"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - powershell
  - environment-variables
  - windows
---

# Windows PowerShell 设置永久环境变量

用 `[System.Environment]::SetEnvironmentVariable("变量名", "值", "User")` 设永久环境变量，需重启终端或 Codex 生效。临时会话级设置用 `$env:变量名="值"`，仅当前窗口有效。

- 依据：Claude 12 提供了两种 PowerShell 命令及其作用范围说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
