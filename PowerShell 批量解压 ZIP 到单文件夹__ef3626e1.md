---
title: "PowerShell 批量解压 ZIP 到单文件夹"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - powershell
  - file-management
  - batch-processing
---

# PowerShell 批量解压 ZIP 到单文件夹

使用 `Get-ChildItem` + `Expand-Archive` 组合可批量解压所有 ZIP 文件到同一目标文件夹，`-Force` 参数覆盖同名文件。命令：`Get-ChildItem -Path "源目录" -Filter *.zip | ForEach-Object { Expand-Archive -Path $_.FullName -DestinationPath "目标目录" -Force }`。此方法无需第三方工具，原生支持 Windows。

- 依据：对话中 Claude 6 提供的 PowerShell 命令及用户 3 的具体路径需求
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]
