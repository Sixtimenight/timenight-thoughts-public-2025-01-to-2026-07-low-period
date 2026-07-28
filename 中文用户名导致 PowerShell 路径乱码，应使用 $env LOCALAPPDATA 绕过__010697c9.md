---
title: "中文用户名导致 PowerShell 路径乱码，应使用 $env:LOCALAPPDATA 绕过"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - powershell
  - path-encoding
  - windows
---

# 中文用户名导致 PowerShell 路径乱码，应使用 $env:LOCALAPPDATA 绕过

当 Windows 用户名含中文字符时，PowerShell 中直接硬编码路径会因编码不匹配而找不到目标。使用 $env:LOCALAPPDATA 环境变量可自动解析系统实际路径（包括乱码部分），避免手动输入用户名导致的路径错误。

- 依据：Claude 28 解释 $env:LOCALAPPDATA 自动读取系统实际路径不需要手动输用户名；用户 29 指出直接写死路径也行但需处理乱码。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]
