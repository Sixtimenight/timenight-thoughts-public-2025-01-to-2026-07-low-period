---
title: "Windows.old 可安全删除的条件与方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Windows.old文件夹能否删除__5e58f841-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Windows.old文件夹能否删除__5e58f841-0|Windows.old文件夹能否删除__5e58f841-0]]"
source_range: "lines 1-185"
tags:
  - ai-chat
  - windows
  - disk-cleanup
  - system-maintenance
---

# Windows.old 可安全删除的条件与方法

Windows.old 是系统升级时自动备份的旧系统目录，用于支持回滚功能。若升级后系统运行正常且不打算回滚，可安全删除。最推荐的方式是使用系统自带的磁盘清理工具（cleanmgr）：Win+R 输入 cleanmgr，选C盘，点击「清理系统文件」，勾选「以前的 Windows 安装」后确定。也可通过 设置 → 系统 → 存储 → 临时文件 中勾选删除。手动在资源管理器删除容易因权限问题残留，不建议。

- 依据：Claude 2 解释了 Windows.old 的本质、删除条件，并推荐 cleanmgr 作为最可靠方式
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Windows.old文件夹能否删除__5e58f841-0|Windows.old文件夹能否删除__5e58f841-0]]
