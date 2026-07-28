---
title: "Claude Pro/Max的聊天与Claude Code共享同一额度池"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/App Store 充值 Claude 的退款风险__5f417094-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/App Store 充值 Claude 的退款风险__5f417094-d|App Store 充值 Claude 的退款风险__5f417094-d]]"
source_range: "lines 301-422"
tags:
  - ai-chat
  - claude
  - claude-code
  - usage-limits
  - needs-verification
---

# Claude Pro/Max的聊天与Claude Code共享同一额度池

Pro和Max订阅下，Claude聊天和Claude Code共用同一个计划额度池。API调用额度是独立的，按API费率计费。判断Claude Code是否消耗聊天额度，关键看认证方式是否通过订阅账户。

- 依据：untrusted_transcript中morphllm.com来源提到Pro and Max usage is one pool across Claude chat and Claude Code. API credit usage is separate
- 来源：[[10-思考/AI对话归档/10-对话/Claude/App Store 充值 Claude 的退款风险__5f417094-d|App Store 充值 Claude 的退款风险__5f417094-d]]
