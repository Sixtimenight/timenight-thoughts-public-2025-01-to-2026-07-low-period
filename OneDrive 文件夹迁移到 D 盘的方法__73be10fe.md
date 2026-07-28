---
title: "OneDrive 文件夹迁移到 D 盘的方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - onedrive
  - powershell
  - disk-migration
  - troubleshooting
---

# OneDrive 文件夹迁移到 D 盘的方法

迁移 OneDrive 数据到 D 盘需先退出 OneDrive（任务栏图标右键→设置→账户→取消链接），然后用 `Move-Item` 移动文件夹，最后重新登录时选择新路径。若进程占用导致权限错误，先 `taskkill /f /im OneDrive.exe` 强制结束进程再移动。重启电脑后直接操作最稳妥。

- 依据：对话中 Claude 10 和 Claude 12 提供的 OneDrive 迁移步骤及权限错误解决方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]
