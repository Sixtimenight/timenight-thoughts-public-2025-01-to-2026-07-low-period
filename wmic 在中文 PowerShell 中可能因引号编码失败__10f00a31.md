---
title: "wmic 在中文 PowerShell 中可能因引号编码失败"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - powershell
  - troubleshooting
---

# wmic 在中文 PowerShell 中可能因引号编码失败

在中文 locale 的 PowerShell 中，`wmic product where "name like '%Office%'"` 可能报「GET 表达式无效」错误。原因是引号被转义为全角字符。替代方案：改用 `Get-WmiObject -Class Win32_Product` PowerShell 原生命令，或用 `wmic product get name, IdentifyingNumber | findstr /i "office"` 管道过滤。

- 依据：用户运行 wmic 命令报错 GET 表达式无效，Claude 给出引号编码问题的解释和替代命令
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]
