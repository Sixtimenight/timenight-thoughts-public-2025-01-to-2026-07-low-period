---
title: "Agent-Reach 的平台支持与路由机制"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Agent-Reach 工具使用指南__09a659b5-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Agent-Reach 工具使用指南__09a659b5-4|Agent-Reach 工具使用指南__09a659b5-4]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - tool
  - agent-reach
---

# Agent-Reach 的平台支持与路由机制

支持 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书等共 13 个平台。当某平台 CLI 停更或失效时，Agent-Reach 会自动切换路由（调整列表顺序而非重写代码），`agent-reach doctor` 永远告诉用户当前走的是哪条后端。

- 依据：对话与 CLAUDE.md 均提到 13 个平台，路由切换机制通过调整列表顺序实现，doctor 命令报告当前后端。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Agent-Reach 工具使用指南__09a659b5-4|Agent-Reach 工具使用指南__09a659b5-4]]
