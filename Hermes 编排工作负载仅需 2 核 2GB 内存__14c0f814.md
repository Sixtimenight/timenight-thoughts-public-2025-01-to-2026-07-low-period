---
title: "Hermes 编排工作负载仅需 2 核 2GB 内存"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/WSL2安装到D盘__a2e94e8b-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/WSL2安装到D盘__a2e94e8b-f|WSL2安装到D盘__a2e94e8b-f]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - resource-planning
  - hermes
---

# Hermes 编排工作负载仅需 2 核 2GB 内存

由于 Hermes 只负责编排 agent 和调用外部 API，不运行模型本身，技术需求很低。2 核 CPU 和 2GB RAM 即可满足运行要求。

- 依据：对话中明确指出 2 cores and 2GB RAM is sufficient since Hermes only orchestrates agents and calls external APIs。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/WSL2安装到D盘__a2e94e8b-f|WSL2安装到D盘__a2e94e8b-f]]
