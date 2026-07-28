---
title: "OpenClaw 有专用的 Ollama 提供者"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]"
source_range: "lines 301-450"
tags:
  - ai-chat
  - ai-infra
  - ollama
  - local-inference
---

# OpenClaw 有专用的 Ollama 提供者

OpenClaw 内置 Ollama 提供者，支持自动发现和模型拉取。Hermes 通过连接任意 OpenAI 兼容端点来覆盖 Ollama、vLLM、llama.cpp 及大多数本地推理栈。两者都能在 MacBook 上实现完全本地、完全私有的部署。

- 依据：untrusted_transcript 中对本地推理支持的对比
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]
