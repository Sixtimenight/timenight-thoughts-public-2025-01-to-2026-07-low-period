---
title: "使用 $null 重定向创建空文件可能存在编码问题"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe|PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe]]"
source_range: "lines 1-72"
tags:
  - ai-chat
  - powershell
---

# 使用 $null 重定向创建空文件可能存在编码问题

通过 `$null > 文件名` 可以利用输出重定向快速生成空文件，但在旧版本 PowerShell 中可能会引入编码标识导致文件大小非零，因此对文件大小有严苛要求时建议使用 New-Item。

- 依据：片段中 Gemini 2 回答的第三部分
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe|PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe]]
