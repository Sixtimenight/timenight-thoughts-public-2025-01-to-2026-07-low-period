---
title: "FL Studio 用 Mixer 磁盘录音功能录制 Playlist 输出（无需 Edison）"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/FL的melody插件介绍__40128ee126.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/FL的melody插件介绍__40128ee126|FL的melody插件介绍__40128ee126]]"
source_range: "lines 301-514"
tags:
  - ai-chat
  - fl-studio
  - audio-routing
  - recording
---

# FL Studio 用 Mixer 磁盘录音功能录制 Playlist 输出（无需 Edison）

在 Mixer 中选一个空 Insert 通道，点亮磁盘录音图标（Disk recording），然后在上方点 Record 按钮并选择 `Audio into the Playlist as an audio clip`，播放后音频会实时录制到 Playlist。录 Master 总线则直接在 Master 通道点亮磁盘按钮。

- 依据：ChatGPT 16 提供了不用 Edison 的硬录音流程：Mixer 轨道 → 打开磁盘图标 → Record → 播放 → 自动录到 Playlist。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/FL的melody插件介绍__40128ee126|FL的melody插件介绍__40128ee126]]
