---
title: "Wallpaper Engine Playlist 文件默认存储路径"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Steam壁纸软件分组切换功能__41ee684d-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Steam壁纸软件分组切换功能__41ee684d-8|Steam壁纸软件分组切换功能__41ee684d-8]]"
source_range: "lines 76-337"
tags:
  - ai-chat
  - wallpaper-engine
  - 文件路径
  - 配置
---

# Wallpaper Engine Playlist 文件默认存储路径

WE 的 playlist 文件默认存储在 `%LOCALAPPDATA%\wallpaper_engine\playlists\` 目录下，每个 `.json` 文件对应在 WE 中创建的一个 Playlist。脚本通过扫描该目录自动发现所有 Playlist，无需用户手动配置路径。如安装盘非 C 盘，需修改脚本中的 WE_PLAYLIST_DIR 变量。

- 依据：untrusted_transcript 中关于 Playlist 路径的说明及脚本内 WE_PLAYLIST_DIR 变量定义
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Steam壁纸软件分组切换功能__41ee684d-8|Steam壁纸软件分组切换功能__41ee684d-8]]
