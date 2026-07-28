---
title: "AutoHotkey v2 可实现 Wallpaper Engine 多 Playlist 整组切换"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Steam壁纸软件分组切换功能__41ee684d-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Steam壁纸软件分组切换功能__41ee684d-8|Steam壁纸软件分组切换功能__41ee684d-8]]"
source_range: "lines 76-337"
tags:
  - ai-chat
  - autohotkey
  - wallpaper-engine
  - playlist
  - 桌面工具
---

# AutoHotkey v2 可实现 Wallpaper Engine 多 Playlist 整组切换

通过 AHK v2 脚本可实现对 Wallpaper Engine 多 Playlist 的整组风格切换，支持 Ctrl+Alt+N/P 快捷键切换下一/上一 Playlist、定时自动轮换（默认 60 分钟）、系统托盘图标及右键菜单。脚本自动扫描 WE 默认 Playlist 目录下的 .json 文件，无需手动填写壁纸路径。配置项集中在脚本顶部（WE_EXE 路径、WE_PLAYLIST_DIR、AUTO_SWITCH_MINUTES），便于按实际环境修改。

- 依据：untrusted_transcript 中 Claude 生成的 WE_PlaylistSwitcher.ahk 脚本及使用说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Steam壁纸软件分组切换功能__41ee684d-8|Steam壁纸软件分组切换功能__41ee684d-8]]
