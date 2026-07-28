---
title: "Uninstall-Package 可能静默失败，报告成功但未真正卸载"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - powershell
  - windows
  - uninstall
  - troubleshooting
---

# Uninstall-Package 可能静默失败，报告成功但未真正卸载

PowerShell 的 `Get-Package`/`Uninstall-Package` 组合对许多应用会返回成功状态但实际未卸载。遇到这种情况应改用注册表方式：读取每个程序的 `UninstallString`，用 `Start-Process` 直接调用其卸载可执行文件。注意路径中可能含空格或已移动，需验证路径有效性。

- 依据：对话中多次提到 Uninstall-Package 报告成功但未实际卸载，最终转向注册表方法调用卸载可执行文件
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
