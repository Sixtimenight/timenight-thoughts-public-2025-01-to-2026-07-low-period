---
title: "PowerShell 批量卸载软件脚本模板"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - powershell
  - automation
  - software-cleanup
  - scripting
---

# PowerShell 批量卸载软件脚本模板

使用 `Get-Package` + `Uninstall-Package` 循环批量卸载。脚本模式：定义 `$toRemove` 数组存放软件名，遍历中先用 `Get-Package -ErrorAction SilentlyContinue` 检测是否存在，存在则 `Uninstall-Package -Name $app -Force` 执行卸载，并输出状态提示。执行前建议先注释掉 `Uninstall-Package` 行做 dry-run，确认匹配正确后再放开执行。注意 `GameBuff` 等名称混乱的条目可能无法被 `Get-Package` 匹配，需手动在控制面板删除。

- 依据：Claude 18 和 Claude 22 分别提供了完整脚本模板，并提醒了 dry-run 和名称匹配问题。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
