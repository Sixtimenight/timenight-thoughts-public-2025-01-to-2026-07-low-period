---
title: "$env:DESKTOP 在中文系统或 OneDrive 桌面时可能解析错误"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - powershell
  - path-resolution
  - cross-region
---

# $env:DESKTOP 在中文系统或 OneDrive 桌面时可能解析错误

使用 `$env:DESKTOP` 导出文件时，中文 Windows 或 OneDrive 托管桌面的用户可能找不到生成的文件。应改用 `[Environment]::GetFolderPath("Desktop")` 获取准确的桌面路径。

- 依据：用户反馈命令执行无报错但桌面找不到 txt 文件，Claude 指出 $env:DESKTOP 路径解析问题并建议用 GetFolderPath 替代
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
