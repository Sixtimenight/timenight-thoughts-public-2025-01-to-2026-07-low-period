---
title: "Mac 上 gallery-dl 的配置路径与命令差异"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - tool-config
  - macos
  - gallery-dl
---

# Mac 上 gallery-dl 的配置路径与命令差异

Mac 上 gallery-dl 配置文件位于 `~/.config/gallery-dl/config.json`，与 Windows 不同。安装可通过 `pip3 install gallery-dl` 或 Homebrew 的 `brew install gallery-dl`。cookies-from-browser 在 Mac 上可正常使用，不会有 Windows 的 DPAPI 解密问题。路径分隔符从 `\` 变为 `/`，其他命令格式一致。

- 依据：Claude 24 消息中关于 Mac 上 gallery-dl 安装、配置路径和 cookies-from-browser 的说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
