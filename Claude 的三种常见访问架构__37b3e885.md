---
title: "Claude 的三种常见访问架构"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Claude中转与对话体的性能差异__099ecd2a-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Claude中转与对话体的性能差异__099ecd2a-e|Claude中转与对话体的性能差异__099ecd2a-e]]"
source_range: "lines 1-40"
tags:
  - ai-chat
  - architecture
  - claude
---

# Claude 的三种常见访问架构

通过 Claude 的访问方式可归为三类：基于 API 的调用（如在 Artifact 中嵌套调用）、第三方客户端、反代/中转服务。不同架构在延迟、上下文保留和稳定性上表现各异。

- 依据：Claude 在回复中明确列出 API、第三方客户端、反代服务三种场景以供用户确认
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Claude中转与对话体的性能差异__099ecd2a-e|Claude中转与对话体的性能差异__099ecd2a-e]]
