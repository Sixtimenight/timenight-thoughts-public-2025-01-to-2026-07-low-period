---
title: "PowerShell 删除 $Windows.~BT 需用单引号避免变量解析"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0|Windows 11安装程序卡住__37aec47f-0]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - powershell
  - file-management
  - command-line
---

# PowerShell 删除 $Windows.~BT 需用单引号避免变量解析

在 PowerShell 中删除 `C:\$Windows.~BT` 时，双引号会被解析为变量（`$Windows`），导致路径未找到错误。正确写法是使用单引号：`Remove-Item -Recurse -Force 'C:\$Windows.~BT'`。CMD 中则使用 `rmdir /s /q "C:\$Windows.~BT"`。

- 依据：Claude 在消息 019d35f1-1aa8-7ca4-bb23-75962066ff58 中指出 `$Windows` 被当作变量，修复方案是使用单引号。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0|Windows 11安装程序卡住__37aec47f-0]]
