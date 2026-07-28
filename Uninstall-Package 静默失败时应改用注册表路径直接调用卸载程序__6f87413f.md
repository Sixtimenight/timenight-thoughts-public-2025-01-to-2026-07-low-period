---
title: "Uninstall-Package 静默失败时应改用注册表路径直接调用卸载程序"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 1201-1500"
tags:
  - ai-chat
  - powershell
  - windows
  - uninstall
  - registry
---

# Uninstall-Package 静默失败时应改用注册表路径直接调用卸载程序

`Get-Package` / `Uninstall-Package` 对不走标准 Windows 包管理路径的软件（如 SQL Server）会静默失败——找得到但卸载时不报错也没真删。可靠做法是读取注册表 `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*` 和 `WOW6432Node` 下的 `UninstallString`，然后用 `Start-Process` 直接调用该命令，并附加 `/quiet /norestart` 参数。

- 依据：Claude 24 指出 Get-Package/Uninstall-Package 的老问题，并给出基于注册表路径的直接调用方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
