---
title: "用 PowerShell 列出已安装软件并保存到桌面（自动适配路径）"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - powershell
  - windows
  - package-management
---

# 用 PowerShell 列出已安装软件并保存到桌面（自动适配路径）

使用 `[Environment]::GetFolderPath("Desktop")` 获取桌面路径，比硬编码更可靠。命令：`$desktop = [Environment]::GetFolderPath("Desktop"); Get-Package | Select-Object Name, Version | Sort-Object Name | Out-File "$desktop\installed.txt"`。运行后文件会出现在实际桌面路径下，无论桌面在本地还是 OneDrive。

- 依据：untrusted_transcript 中提供了两种写法：硬编码路径和自动获取桌面路径的 PowerShell 命令
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
