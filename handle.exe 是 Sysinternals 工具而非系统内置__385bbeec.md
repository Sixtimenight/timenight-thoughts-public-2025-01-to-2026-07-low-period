---
title: "handle.exe 是 Sysinternals 工具而非系统内置"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - sysinternals
  - troubleshooting
  - powershell
---

# handle.exe 是 Sysinternals 工具而非系统内置

`handle.exe` 用于查看哪个进程占用了某个文件或文件夹，但它不是 Windows 系统自带工具，需要从 Sysinternals 单独下载安装。PowerShell 原生无法调用它。当 `Move-Item` 因权限失败时，可重启电脑后直接操作避免占用，或使用 `taskkill` 结束占用进程。

- 依据：对话中 Claude 14 解释 handle.exe 非系统内置及替代方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]
