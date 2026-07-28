---
title: "安卓与Linux发行版的用户空间架构差异"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/安卓与Linux关系详解__062e3e78-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/安卓与Linux关系详解__062e3e78-a|安卓与Linux关系详解__062e3e78-a]]"
source_range: "lines 1-75"
tags:
  - ai-chat
  - tech-os
---

# 安卓与Linux发行版的用户空间架构差异

传统Linux发行版依赖GNU工具链和X Window桌面环境，而安卓使用ART虚拟机、Bionic Libc和Java API框架，且默认不包含bash、ssh等标准Linux用户工具。

- 依据：用户空间不同...Bionic Libc...专属框架层...没有标准Linux用户工具
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/安卓与Linux关系详解__062e3e78-a|安卓与Linux关系详解__062e3e78-a]]
