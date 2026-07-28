---
title: "通过 Win32 API 调用设置系统桌面壁纸"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/壁纸分组一键切换功能__36f0edf8-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/壁纸分组一键切换功能__36f0edf8-7|壁纸分组一键切换功能__36f0edf8-7]]"
source_range: "lines 301-411"
tags:
  - ai-chat
  - desktop-wallpaper
  - win32-api
  - powershell
---

# 通过 Win32 API 调用设置系统桌面壁纸

脚本通过内嵌 C# 代码调用 SystemParametersInfo 函数（uAction=20），将指定图片路径设置为桌面壁纸，并刷新系统参数。

- 依据：untrusted_transcript 包含 Add-Type 定义的 Wallpaper 类，使用 SystemParametersInfo(20, 0, path, 3) 设置壁纸。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/壁纸分组一键切换功能__36f0edf8-7|壁纸分组一键切换功能__36f0edf8-7]]
