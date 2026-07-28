---
title: "Wallpaper Engine 支持通过命令行切换播放列表"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Steam壁纸软件分组切换功能__41ee684d-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Steam壁纸软件分组切换功能__41ee684d-8|Steam壁纸软件分组切换功能__41ee684d-8]]"
source_range: "lines 1-75"
tags:
  - ai-chat
  - steam
  - wallpaper-engine
  - cli
---

# Wallpaper Engine 支持通过命令行切换播放列表

Wallpaper Engine（wallpaper32.exe）提供 CLI 接口，调用格式为 `wallpaper32.exe -control openPlaylist -playlist "路径"`，可用于按组切换壁纸播放列表。这是实现一键分组切换功能的技术基础。

- 依据：对话中 Claude 确认 WE 命令行接口可用，并生成了调用该接口的 AHK 脚本
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Steam壁纸软件分组切换功能__41ee684d-8|Steam壁纸软件分组切换功能__41ee684d-8]]
