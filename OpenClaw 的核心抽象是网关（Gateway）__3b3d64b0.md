---
title: "OpenClaw 的核心抽象是网关（Gateway）"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]"
source_range: "lines 301-450"
tags:
  - ai-chat
  - ai-infra
  - openclaw
  - architecture
---

# OpenClaw 的核心抽象是网关（Gateway）

OpenClaw 的中央抽象是一个持久化进程（Node.js），位于用户与 Agent 之间，负责路由、权限、频道集成、技能分发和外部连接。AI 模型在底部是插件化的，网关独立于模型持久存在——更换模型不会丢失会话、钩子、技能或频道集成。

- 依据：untrusted_transcript 中对 OpenClaw gateway 的架构描述
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]
