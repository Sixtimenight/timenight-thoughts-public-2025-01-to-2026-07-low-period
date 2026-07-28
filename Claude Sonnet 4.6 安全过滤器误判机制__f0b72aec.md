---
title: "Claude Sonnet 4.6 安全过滤器误判机制"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-17-消息16009-17009.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-17-消息16009-17009|主对话完整版-17-消息16009-17009]]"
source_range: "lines 13951-14250"
tags:
  - ai-chat
  - ai-safety
  - claude
  - false-positive
---

# Claude Sonnet 4.6 安全过滤器误判机制

Claude Sonnet 4.6 自带安全内容检测机制，基于关键词和上下文触发拦截。当对话涉及「毒药、致死、生物防治、巧克力毒性」等词汇时，容易被误判为危险/有害内容，导致对话被强制暂停。提供两个选项：「Continue with Sonnet 4」降级到旧版模型继续对话（安全限制更宽松），或「Give feedback」向Anthropic提交误判反馈以优化过滤器。

- 依据：消息16009-17009中关于Sonnet 4.6安全拦截的说明
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-17-消息16009-17009|主对话完整版-17-消息16009-17009]]
