---
title: "用System Prompt模拟Claude记忆的API方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Claude账号转换时的记忆迁移方法__1d86aa34-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Claude账号转换时的记忆迁移方法__1d86aa34-4|Claude账号转换时的记忆迁移方法__1d86aa34-4]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - api
  - memory
---

# 用System Prompt模拟Claude记忆的API方案

使用NextChat或LobeChat等自托管界面配合第三方API时，Claude.ai的跨会话记忆功能不可用（API无此功能）。折中方案是将完整的背景记忆文档固定在System Prompt中，每次对话自动加载，从而模拟记忆效果。该方案需要维护一份结构化的个人背景文档，内容涵盖身份背景、工作经历、资源人脉、技术账户和兴趣等维度。

- 依据：Claude在对话中建议将记忆文档塞进System Prompt以模拟记忆效果，并推荐NextChat和LobeChat作为支持Anthropic API的自托管对话界面
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Claude账号转换时的记忆迁移方法__1d86aa34-4|Claude账号转换时的记忆迁移方法__1d86aa34-4]]
