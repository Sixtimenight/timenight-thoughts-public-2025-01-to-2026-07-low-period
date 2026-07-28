---
title: "PowerShell 单行命令删除 Minecraft 目录"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/这是为什么__ff1f2828-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/这是为什么__ff1f2828-9|这是为什么__ff1f2828-9]]"
source_range: "lines 1-215"
tags:
  - ai-chat
  - powershell
  - minecraft
  - file-management
---

# PowerShell 单行命令删除 Minecraft 目录

使用 `Remove-Item -Path "$env:APPDATA\.minecraft" -Recurse -Force` 可直接删除整个 `.minecraft` 文件夹（包含存档、Mod、资源包、配置等，无法恢复）。若只想清理空间但保留存档，可仅删除 `versions` 和 `libraries` 子目录。建议先备份整个 `.minecraft` 文件夹到其他盘再执行删除。

- 依据：Claude 6 提供了完整删除命令及部分删除的替代方案，并标注了数据丢失风险
- 来源：[[10-思考/AI对话归档/10-对话/Claude/这是为什么__ff1f2828-9|这是为什么__ff1f2828-9]]
