---
title: "PowerShell 删除文件夹使用 Remove-Item 而非 rmdir"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0|Windows 11安装程序卡住__37aec47f-0]]"
source_range: "lines 301-413"
tags:
  - ai-chat
  - powershell
  - remove-item
  - cmd-vs-ps
---

# PowerShell 删除文件夹使用 Remove-Item 而非 rmdir

PowerShell 中 rmdir 是 Remove-Item 的别名，但不完全支持 CMD 的 /s /q 参数。正确语法是 Remove-Item -Recurse -Force <路径>，其中 -Recurse 等效于 /s，-Force 等效于 /q。

- 依据：用户用 rmdir /s /q 在 PowerShell 中报 ParameterBindingException，Claude 给出 Remove-Item -Recurse -Force 替代方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0|Windows 11安装程序卡住__37aec47f-0]]
