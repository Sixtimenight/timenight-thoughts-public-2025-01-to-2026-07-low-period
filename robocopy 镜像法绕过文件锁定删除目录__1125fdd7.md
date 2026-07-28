---
title: "robocopy 镜像法绕过文件锁定删除目录"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Windows.old文件夹能否删除__5e58f841-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Windows.old文件夹能否删除__5e58f841-0|Windows.old文件夹能否删除__5e58f841-0]]"
source_range: "lines 1-185"
tags:
  - ai-chat
  - robocopy
  - powershell
  - file-locking
  - workaround
---

# robocopy 镜像法绕过文件锁定删除目录

当 takeown + icacls + rd 仍因文件被系统锁定而卡住时，可使用 robocopy 镜像法：先 mkdir C:\empty_temp 创建空目录，然后执行 robocopy "C:\empty_temp" "C:\Windows.old" /MIR /R:0 /W:0 将 Windows.old 内容清空，最后 rd /s /q "C:\Windows.old" 删除空壳目录。/MIR 镜像模式会删除目标中所有文件，/R:0 /W:0 禁止重试和等待。

- 依据：Claude 6 提供了 robocopy 作为处理锁定文件的核弹方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Windows.old文件夹能否删除__5e58f841-0|Windows.old文件夹能否删除__5e58f841-0]]
