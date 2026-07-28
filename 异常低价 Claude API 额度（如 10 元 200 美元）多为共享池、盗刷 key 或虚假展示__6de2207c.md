---
title: "异常低价 Claude API 额度（如 10 元/200 美元）多为共享池、盗刷 key 或虚假展示"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Claude账号转换时的记忆迁移方法__1d86aa34-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Claude账号转换时的记忆迁移方法__1d86aa34-4|Claude账号转换时的记忆迁移方法__1d86aa34-4]]"
source_range: "lines 301-448"
tags:
  - ai-chat
  - security
  - fraud-detection
---

# 异常低价 Claude API 额度（如 10 元/200 美元）多为共享池、盗刷 key 或虚假展示

可疑特征包括：远低于官方定价的额度、无法验证实际 model 字段、响应速度与质量异常。验证方法是通过 API 返回的 model 字段确认实际模型，并用小量测试响应质量与速度。大额充值风险较高。

- 依据：Claude 14 在对话中分析了 10 元/200 美元额度的四种可能：共享账号池、盗刷 key、虚假余额、套壳降级，并建议通过 model 字段和响应测试来验证。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Claude账号转换时的记忆迁移方法__1d86aa34-4|Claude账号转换时的记忆迁移方法__1d86aa34-4]]
