---
title: "Windows 上 gallery-dl 的 PATH 问题解决方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - tool
  - windows
  - python
  - gallery-dl
  - troubleshooting
---

# Windows 上 gallery-dl 的 PATH 问题解决方案

在 Windows PowerShell 中直接运行 `gallery-dl` 会报 CommandNotFoundException。根本原因是 Python Scripts 目录未加入 PATH，或 Microsoft Store 安装的 Python 未正确注册。解决方案是使用 `python -m gallery_dl`（注意模块名用下划线），绕过 PATH 查找直接以模块方式运行。

- 依据：用户多次运行 gallery-dl 报 CommandNotFoundException，最终通过 `python -m gallery_dl` 解决。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]
