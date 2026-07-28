---
title: "Edge用户数据目录迁移到D盘的符号链接方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - edge
  - windows
  - symlink
  - disk-management
---

# Edge用户数据目录迁移到D盘的符号链接方案

Edge官方不提供GUI设置来更改数据目录。推荐使用mklink符号链接：先用robocopy将C盘Edge用户数据移动到D盘目标目录（robocopy "C:\Users\用户名\AppData\Local\Microsoft\Edge\User Data" "D:\EdgeUserData" /E /MOVE），然后用mklink /D创建目录符号链接指向D盘。需管理员权限CMD执行，且Edge必须完全关闭。

- 依据：Claude提供了robocopy + mklink /D的具体命令序列，并解释了原理是C盘留链接、实际数据在D盘，对Edge完全透明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]
