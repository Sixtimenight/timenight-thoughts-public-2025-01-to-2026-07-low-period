---
title: "TOML 中用单引号字面字符串可避免 Windows 路径的反斜杠转义问题"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]"
source_range: "lines 301-488"
tags:
  - ai-chat
  - toml
  - windows-paths
  - config
---

# TOML 中用单引号字面字符串可避免 Windows 路径的反斜杠转义问题

在 TOML 配置文件中，用单引号（字面字符串）包裹 Windows 路径可以确保反斜杠按字面值处理，不会被当成转义符。这样路径 `C:\Users\用户名\...` 在磁盘上的真实单斜杠形式与文件内容完全一致，无需写成双斜杠。

- 依据：untrusted_transcript 中 Claude 10 明确说明单引号字符串里反斜杠就是反斜杠本身，不会被当成转义符处理
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]
