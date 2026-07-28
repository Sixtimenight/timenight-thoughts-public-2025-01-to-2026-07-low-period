---
title: "Windows 扩展长度路径前缀 `\\\\?\\` 是合法语法而非转义产物"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]"
source_range: "lines 301-488"
tags:
  - ai-chat
  - windows-paths
  - unc
  - extended-length
---

# Windows 扩展长度路径前缀 `\\?\` 是合法语法而非转义产物

`\\?\C:\...` 开头的双反斜杠是 Windows 的扩展长度路径前缀，用于告诉系统按长路径规则处理，不是 TOML 转义出来的。这是原文件中本来就有的合法写法，与编码问题无关，应保留原样。

- 依据：untrusted_transcript 中 Claude 10 解释了 `\\?\` 前缀是 Windows 特殊路径语法
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]
