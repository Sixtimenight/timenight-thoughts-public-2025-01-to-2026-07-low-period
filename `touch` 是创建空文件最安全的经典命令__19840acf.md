---
title: "`touch` 是创建空文件最安全的经典命令"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/macOS _ Linux 创建空文件常用什么命令？__b1db582e08.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/macOS _ Linux 创建空文件常用什么命令？__b1db582e08|macOS _ Linux 创建空文件常用什么命令？__b1db582e08]]"
source_range: "lines 1-78"
tags:
  - ai-chat
  - needs-verification
---

# `touch` 是创建空文件最安全的经典命令

`touch` 命令在目标文件不存在时会自动创建大小为 0 的空文件；如果文件已存在，它仅更新时间戳而不会清空原有内容，因此比输出重定向更安全。

- 依据：touch 命令原本的设计初衷是用来修改文件的时间戳...如果它发现您指定的文件不存在，它就会自动为您创建一个大小为 0 的空文件
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/macOS _ Linux 创建空文件常用什么命令？__b1db582e08|macOS _ Linux 创建空文件常用什么命令？__b1db582e08]]
