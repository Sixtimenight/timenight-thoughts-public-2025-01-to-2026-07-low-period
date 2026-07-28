---
title: "Windows 用户名含中文导致路径乱码"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - windows
  - localization
  - path-encoding
---

# Windows 用户名含中文导致路径乱码

当 Windows 用户名包含中文字符（如 六时夜）时，文件路径中的用户名可能显示为乱码（如 鍏椂澶），导致基于硬编码路径的命令找不到目标文件夹。建议使用 `$env:LOCALAPPDATA` 等环境变量而非手动拼接路径来避免此问题。

- 依据：用户用户名 六时夜 在文件路径中显示为 鍏椂澶，Claude 多次使用 $env:LOCALAPPDATA 绕过此问题
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Steam PVZ游戏可执行文件提取错误__7e612766-9|Steam PVZ游戏可执行文件提取错误__7e612766-9]]
