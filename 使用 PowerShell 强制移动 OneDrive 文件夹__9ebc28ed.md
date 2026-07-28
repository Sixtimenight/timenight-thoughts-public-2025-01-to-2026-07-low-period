---
title: "使用 PowerShell 强制移动 OneDrive 文件夹"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]"
source_range: "lines 301-371"
tags:
  - ai-chat
  - needs-verification
---

# 使用 PowerShell 强制移动 OneDrive 文件夹

可以通过先终止 OneDrive 进程，再使用 Move-Item 命令将文件夹迁移到其他盘符。如果遇到权限错误，需要以管理员身份运行 PowerShell 执行相同命令。移动完成后需重新登录 OneDrive 并指向新路径。

- 依据：包含 taskkill 和 Move-Item 命令的对话片段
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]
