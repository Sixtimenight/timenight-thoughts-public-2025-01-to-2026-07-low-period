---
title: "WSL 无法通过 Get-Package 卸载，需用专用方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - windows
  - powershell
  - wsl
  - software-cleanup
---

# WSL 无法通过 Get-Package 卸载，需用专用方法

Windows Subsystem for Linux 是特殊组件，`Get-Package` / `Uninstall-Package` 无法移除。推荐三种方式：① 设置 → 系统 → 可选功能 → 更多 Windows 功能 → 取消勾选「适用于 Linux 的 Windows 子系统」并重启；② PowerShell 管理员运行 `Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -NoRestart` 后重启；③ `winget uninstall --id Microsoft.WSL`。删完后用 `Get-Package` 确认消失，若仍在则用方式①最稳。

- 依据：Claude 14 在对话中指出 WSL 需用专门方式删除，并提供了三种方法，其中图形界面方式走 Windows 功能组件路径最可靠。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
