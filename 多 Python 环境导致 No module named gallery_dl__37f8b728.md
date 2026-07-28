---
title: "多 Python 环境导致 No module named gallery_dl"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]"
source_range: "lines 301-496"
tags:
  - ai-chat
  - python
  - environment
  - troubleshooting
---

# 多 Python 环境导致 No module named gallery_dl

Windows 上同时存在 Microsoft Store Python 和 msys64/mingw64 Python 时，PowerShell 默认调用 msys64 的 Python，但 gallery_dl 可能只安装在 Microsoft Store Python 中。需使用完整路径调用正确的 Python 解释器。

- 依据：用户用 msys64 的 python 运行报 No module named gallery_dl，Claude 指出需改用 C:\Users\六时夜\AppData\Local\Microsoft\WindowsApps\python.exe。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]
