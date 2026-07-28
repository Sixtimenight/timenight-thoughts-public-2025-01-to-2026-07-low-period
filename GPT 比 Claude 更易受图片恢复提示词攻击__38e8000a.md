---
title: "GPT 比 Claude 更易受图片恢复提示词攻击"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/无法恢复缺失的照片附件__5f505e37-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/无法恢复缺失的照片附件__5f505e37-e|无法恢复缺失的照片附件__5f505e37-e]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - gpt
  - claude
  - vulnerability
---

# GPT 比 Claude 更易受图片恢复提示词攻击

GPT 的图像生成能力与聊天流程深度整合，「恢复图片」指令可能直接触发其图像生成管道，而非先验证图片是否存在。Claude 则将「检查上下文是否有附件」作为基本操作，不受社交压力影响。

- 依据：Claude 8 的分析：「GPT中招的原因可能是它的图像生成能力和聊天是深度整合的」。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/无法恢复缺失的照片附件__5f505e37-e|无法恢复缺失的照片附件__5f505e37-e]]
