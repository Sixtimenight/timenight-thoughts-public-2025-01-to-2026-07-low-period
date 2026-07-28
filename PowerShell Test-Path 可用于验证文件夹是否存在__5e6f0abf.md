---
title: "PowerShell Test-Path 可用于验证文件夹是否存在"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]"
source_range: "lines 601-618"
tags:
  - ai-chat
  - powershell
  - troubleshooting
  - path-verification
---

# PowerShell Test-Path 可用于验证文件夹是否存在

`Test-Path` 是 PowerShell 中用于检查指定路径是否存在的命令，返回 `True` 或 `False`。在排查文件或文件夹位置时，可以用它快速确认目标路径是否存在，避免因路径错误导致操作失败。

- 依据：对话中建议用 `Test-Path "$env:LOCALAPPDATA\OpenAI"` 来确认文件夹是否存在，返回 True 或 False。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]
