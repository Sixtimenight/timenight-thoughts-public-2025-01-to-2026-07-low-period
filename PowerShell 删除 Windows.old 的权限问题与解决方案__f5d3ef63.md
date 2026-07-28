---
title: "PowerShell 删除 Windows.old 的权限问题与解决方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Windows.old文件夹能否删除__5e58f841-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Windows.old文件夹能否删除__5e58f841-0|Windows.old文件夹能否删除__5e58f841-0]]"
source_range: "lines 1-185"
tags:
  - ai-chat
  - powershell
  - permissions
  - takeown
  - icacls
---

# PowerShell 删除 Windows.old 的权限问题与解决方案

直接使用 Remove-Item 或 rd /s /q 删除 Windows.old 大概率因权限不足失败。正确做法是先获取所有权再删除：1) takeown /F "C:\Windows.old" /R /A /D Y 2) icacls "C:\Windows.old" /grant administrators:F /T /C /Q 3) rd /s /q "C:\Windows.old"。其中 /C 参数让 icacls 遇到错误继续执行，rd 比 Remove-Item 对系统目录更稳定。PowerShell 必须以管理员身份运行。

- 依据：Claude 4 和 Claude 6 提供了完整的命令序列及参数说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Windows.old文件夹能否删除__5e58f841-0|Windows.old文件夹能否删除__5e58f841-0]]
