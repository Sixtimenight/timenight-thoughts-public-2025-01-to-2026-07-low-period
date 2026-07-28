---
title: "TOML 中 Windows 路径应使用单引号字面字符串避免转义问题"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - toml
  - windows-paths
  - best-practice
---

# TOML 中 Windows 路径应使用单引号字面字符串避免转义问题

TOML 双引号字符串会解析 `\` 转义序列，导致 `\U`、`\A` 等被误认为非法转义而报错。Windows 路径中的反斜杠在单引号（字面字符串）中按原样保留，无需加倍转义。因此含中文或反斜杠的 Windows 路径应优先使用单引号包裹。

- 依据：对话中 Claude 确认单引号 TOML 字符串保留反斜杠字面值，双引号字符串中 `\A` 因 A 不是合法转义字符而报错。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]
