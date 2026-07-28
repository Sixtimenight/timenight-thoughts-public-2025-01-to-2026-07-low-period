---
title: "PowerShell 创建空文件的标准命令是 New-Item"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe|PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe]]"
source_range: "lines 1-72"
tags:
  - ai-chat
  - powershell
---

# PowerShell 创建空文件的标准命令是 New-Item

`New-Item -Path 文件名 -ItemType File` 是官方推荐的最标准方法，能精确创建 0 字节的空文件。在编写自动化脚本时语义最清晰、最稳妥。

- 依据：片段中 Gemini 2 回答的第一部分
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe|PowerShell 创建空文件可以使用哪个命令？__5f7e3c2efe]]
