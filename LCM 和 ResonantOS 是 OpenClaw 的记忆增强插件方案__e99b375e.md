---
title: "LCM 和 ResonantOS 是 OpenClaw 的记忆增强插件方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]"
source_range: "lines 451-646"
tags:
  - ai-chat
  - ai-agent
  - memory
  - openclaw
---

# LCM 和 ResonantOS 是 OpenClaw 的记忆增强插件方案

LCM（Martian Engineering 开发）用 SQLite 永久保存每条消息并构建压缩摘要树，避免默认压缩导致信息丢失。ResonantOS 进一步保留完整对话历史、注入项目文档到每轮对话，并通过 cron 任务自动记录失败分析供未来会话读取。

- 依据：Augmented Mind Substack 文章详细介绍了 LCM 和 ResonantOS 的架构设计与记忆保留机制。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]
