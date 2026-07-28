---
title: "PowerShell 5.1 不支持 `&&` 语句分隔符"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae|PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae]]"
source_range: "lines 1-79"
tags:
  - ai-chat
  - powershell
  - troubleshooting
---

# PowerShell 5.1 不支持 `&&` 语句分隔符

在 Windows PowerShell 5.1 中，`&&` 不是有效的语句分隔符，这是 CMD 或 PowerShell 7.0+ 的语法。在 PowerShell 中应使用 `;` 分号来分隔命令，或者切换到 CMD 窗口执行。

- 依据：Transcript shows error "标记“&&”不是此版本中的有效语句分隔符" in PowerShell.
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae|PS D___ curl -fsSL https___claude.ai_install.cmd -o install.cmd && install.cmd &__468b679bae]]
