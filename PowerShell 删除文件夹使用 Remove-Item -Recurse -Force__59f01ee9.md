---
title: "PowerShell 删除文件夹使用 Remove-Item -Recurse -Force"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - powershell
  - file-management
---

# PowerShell 删除文件夹使用 Remove-Item -Recurse -Force

PowerShell 中删除文件夹（含子目录）用 `Remove-Item -Recurse -Force <路径>`，可简写为 `ri -Recurse -Force <路径>`。`$env:LOCALAPPDATA` 等价于 CMD 的 `%LocalAppData%`。需管理员权限运行，否则可能因权限不足失败。

- 依据：Claude 提供了 PowerShell 语法，用户反馈用 CMD 语法会出错
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]
