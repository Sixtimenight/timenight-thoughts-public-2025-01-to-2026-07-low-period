---
title: "DeepSeek V4 API 迁移与兼容性"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8|嘉年华后的懒惰和无力感__1d82ab99-8]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - api
  - migration
  - deepseek
---

# DeepSeek V4 API 迁移与兼容性

V4 支持 OpenAI ChatCompletions 接口和 Anthropic API 两种格式。旧版 API 接口名 deepseek-chat 与 deepseek-reasoner 将在 2026-07-24 后停用，当前这两个名称分别指向 V4-Flash 的非思考模式和思考模式。切换模型只需修改 model_name 为 deepseek-v4-pro 或 deepseek-v4-flash，base_url 保持不变。

- 依据：untrusted_transcript 中 knowledge 卡片明确说明 API 变更与兼容性策略
- 来源：[[10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8|嘉年华后的懒惰和无力感__1d82ab99-8]]
