---
title: "WSL 虚拟磁盘文件位置与手动删除"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Linux 内存占用情况__c1cfe5d9-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Linux 内存占用情况__c1cfe5d9-b|Linux 内存占用情况__c1cfe5d9-b]]"
source_range: "lines 1-248"
tags:
  - ai-chat
  - wsl
  - disk-management
---

# WSL 虚拟磁盘文件位置与手动删除

WSL 的 Linux 文件系统默认安装在 C:\Users\<用户名>\AppData\Local\Packages 下，文件夹名通常包含 Canonical 或发行版名称（如 Ubuntu），其中的 ext4.vhdx 就是虚拟磁盘文件。当 wsl --list 等命令报错时，可直接前往该路径手动删除对应文件夹来释放 C 盘空间。

- 依据：对话中 Claude 指出 WSL 文件位于 Packages 目录下的 ext4.vhdx，并建议手动删除该文件夹
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Linux 内存占用情况__c1cfe5d9-b|Linux 内存占用情况__c1cfe5d9-b]]
