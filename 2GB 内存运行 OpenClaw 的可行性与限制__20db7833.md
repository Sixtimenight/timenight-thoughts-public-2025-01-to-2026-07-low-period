---
title: "2GB 内存运行 OpenClaw 的可行性与限制"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/OpenClaw 中转站是什么__b614be73-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/OpenClaw 中转站是什么__b614be73-4|OpenClaw 中转站是什么__b614be73-4]]"
source_range: "lines 301-414"
tags:
  - ai-chat
  - openclaw
  - needs-verification
---

# 2GB 内存运行 OpenClaw 的可行性与限制

2GB 内存基本够用部署和运行轻量 OpenClaw，但运行大模型 Agent 或多任务时易触发 OOM。建议开启 2~4GB swap 作为缓冲，并使用轻量模型、限制并发来优化内存。

- 依据：Grok 8 指出 2GB 跑 OpenClaw 基本够用，但大模型或多任务易 OOM，推荐开 swap
- 来源：[[10-思考/AI对话归档/10-对话/Grok/OpenClaw 中转站是什么__b614be73-4|OpenClaw 中转站是什么__b614be73-4]]
