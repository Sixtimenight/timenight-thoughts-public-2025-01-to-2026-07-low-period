---
title: "PowerShell 的 `curl` 别名不支持 `-fsSL` 参数"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae|PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae]]"
source_range: "lines 1-79"
tags:
  - ai-chat
  - powershell
  - technical-detail
---

# PowerShell 的 `curl` 别名不支持 `-fsSL` 参数

PowerShell 5.1 中 `curl` 是 `Invoke-WebRequest` 的别名，不支持 `-fsSL` 等 curl 特定参数。若要在 PowerShell 中执行类似操作，必须显式调用 `curl.exe` 而非内置别名。

- 依据：Transcript notes "PowerShell 里的 `curl` 默认是 `Invoke-WebRequest` 的别名，不支持 `-fsSL` 这些参数，所以必须写成 `curl.exe`".
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae|PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae]]
