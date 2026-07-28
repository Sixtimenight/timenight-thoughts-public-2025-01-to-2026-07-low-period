---
title: "Hermes 框架资源需求极低"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/WSL2安装到D盘__a2e94e8b-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/WSL2安装到D盘__a2e94e8b-f|WSL2安装到D盘__a2e94e8b-f]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - hermes
  - vps
---

# Hermes 框架资源需求极低

Hermes 是 agent 编排框架而非 LLM 模型本身，不本地跑推理，因此资源需求很低。2 核 2GB 内存即可满足纯 agent + 调外部 API 的场景。

- 依据：对话中用户确认 Hermes 和 openclaw 一样不是 llm，Claude 据此给出 2核2GB 的配置建议
- 来源：[[10-思考/AI对话归档/10-对话/Claude/WSL2安装到D盘__a2e94e8b-f|WSL2安装到D盘__a2e94e8b-f]]
