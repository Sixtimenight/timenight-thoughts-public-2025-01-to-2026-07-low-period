---
title: "PowerShell 路径中的 $ 符号需用单引号包裹"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0|Windows 11安装程序卡住__37aec47f-0]]"
source_range: "lines 301-413"
tags:
  - ai-chat
  - powershell
  - path
  - variable-interpolation
---

# PowerShell 路径中的 $ 符号需用单引号包裹

PowerShell 会将双引号内的 $Windows 解析为变量，导致路径被错误展开。解决方法是将路径用单引号包裹：'C:\$Windows.~BT'，这样 $ 会被视为字面字符而非变量前缀。

- 依据：用户用双引号 "C:\$Windows.~BT" 时报错路径不存在，Claude 建议改用单引号 'C:\$Windows.~BT'
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0|Windows 11安装程序卡住__37aec47f-0]]
