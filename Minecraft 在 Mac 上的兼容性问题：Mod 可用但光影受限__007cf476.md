---
title: "Minecraft 在 Mac 上的兼容性问题：Mod 可用但光影受限"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - gaming
  - macos
  - minecraft
---

# Minecraft 在 Mac 上的兼容性问题：Mod 可用但光影受限

MC Java 版在 Mac 上完全支持，Forge/Fabric 及绝大多数 Mod（纯 Java 逻辑）跨平台无问题，整合包如 ATM、All of Fabric 运行正常。但 Mac 自 2019 年起不再支持 OpenGL 4.x，苹果已废弃该 API，导致依赖 OpenGL/GLSL 高版本的光影包（如 SEUS、Complementary）无法运行或画面异常，M 系列芯片还需通过 Metal API 兼容层转换，问题更复杂。

- 依据：Claude 28 消息中关于 MC 在 Mac 上 Mod 与光影兼容性的详细说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
