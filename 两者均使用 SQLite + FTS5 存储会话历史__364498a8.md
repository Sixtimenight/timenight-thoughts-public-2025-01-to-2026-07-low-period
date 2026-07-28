---
title: "两者均使用 SQLite + FTS5 存储会话历史"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]"
source_range: "lines 301-450"
tags:
  - ai-chat
  - ai-infra
  - storage
  - openclaw
  - hermes
---

# 两者均使用 SQLite + FTS5 存储会话历史

OpenClaw 将每个 Agent 的记忆索引存储在 ~/.openclaw/memory/{agentId}.sqlite。两者都使用 SQLite 全文搜索，但积累哲学不同：Hermes 强制纪律，OpenClaw 提供灵活性。

- 依据：untrusted_transcript 中对存储方案的说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]
