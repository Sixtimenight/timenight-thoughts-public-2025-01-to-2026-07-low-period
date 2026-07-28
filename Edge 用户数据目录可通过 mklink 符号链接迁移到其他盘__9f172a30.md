---
title: "Edge 用户数据目录可通过 mklink 符号链接迁移到其他盘"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]"
source_range: "lines 301-546"
tags:
  - ai-chat
  - edge
  - windows
  - data-migration
  - symlink
---

# Edge 用户数据目录可通过 mklink 符号链接迁移到其他盘

使用 `mklink /D` 命令将 Edge 的 User Data 目录链接到非系统盘，例如 `mklink /D "C:\Users\六时夜\AppData\Local\Microsoft\Edge\User Data" "D:\EdgeUserData"`。成功后在原路径会显示 `<<===>>` 标记，实际数据写入目标盘，C盘只保留链接不占空间。操作前需关闭 Edge。

- 依据：对话中用户执行 mklink /D 命令并确认 <<===>> 符号出现，Claude 确认符号链接建立成功。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]
