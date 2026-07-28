---
title: "Codex 接入腾讯 IMA 知识库的三种方式"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016|主对话完整版-32-消息31017-32016]]"
source_range: "lines 14176-14475"
tags:
  - ai-chat
  - codex
  - ima
  - mcp
  - skill
---

# Codex 接入腾讯 IMA 知识库的三种方式

原生状态下 Codex 无法直接读取 IMA 知识库，因为 IMA 有独立鉴权体系和私有向量存储。三种可行方案：1) MCP 标准接入——将 IMA 检索接口封装为 MCP Server，用 `codex mcp add` 挂载；2) 自定义 Codex Skill——在 `.agents/skills` 目录下编写 Skill，通过 HTTP 调用 IMA 的 `/wiki/search`、`/wiki/read` 接口；3) 中转 API 网关——用 Node/Shell 脚本做一层转发，适合临时场景。关键边界：默认仅开放读取权限，写入需额外授权。

- 依据：消息 31664 完整讨论了 Codex 与 IMA 知识库的三种接入方案及能力边界
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016|主对话完整版-32-消息31017-32016]]
