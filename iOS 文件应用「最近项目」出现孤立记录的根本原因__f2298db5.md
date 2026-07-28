---
title: "iOS 文件应用「最近项目」出现孤立记录的根本原因"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/iOS文件app删除失败问题__655865c0-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/iOS文件app删除失败问题__655865c0-b|iOS文件app删除失败问题__655865c0-b]]"
source_range: "lines 301-533"
tags:
  - ai-chat
  - ios
  - 文件系统
  - 最近项目
  - 孤立记录
---

# iOS 文件应用「最近项目」出现孤立记录的根本原因

当第三方应用（如 Documents）在自己的沙盒内删除文件时，它只清理了自身沙盒中的数据，没有通知 iOS 系统去更新「最近项目」列表。iOS 没有自动检测并清理这类孤立记录的机制，导致文件本体已不存在，但「最近项目」中仍保留历史条目，表现为无法删除的幽灵记录。

- 依据：Claude 34 解释了 Documents 下载文件时 iOS 记录访问历史，删除时未同步通知系统；Claude 30 确认「最近项目」是系统级数据库，文件 app 无法自行清理。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/iOS文件app删除失败问题__655865c0-b|iOS文件app删除失败问题__655865c0-b]]
