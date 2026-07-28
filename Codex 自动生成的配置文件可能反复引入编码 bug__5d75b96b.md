---
title: "Codex 自动生成的配置文件可能反复引入编码 bug"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]"
source_range: "lines 301-488"
tags:
  - ai-chat
  - codex
  - config-management
  - bug-recurrence
---

# Codex 自动生成的配置文件可能反复引入编码 bug

Codex 会自动维护 config.toml 中的 `[marketplaces...]` 和 `[mcp_servers.node_repl.env]` 等字段。如果 Codex 再次自动写入文件（如更新 marketplace 缓存时间戳或重新生成运行时路径），很可能重新触发同一个编码 bug，把中文用户名再次写成乱码。

- 依据：untrusted_transcript 中 Claude 8 警告 Codex 自动写入可能重新踩到同一个编码 bug
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]
