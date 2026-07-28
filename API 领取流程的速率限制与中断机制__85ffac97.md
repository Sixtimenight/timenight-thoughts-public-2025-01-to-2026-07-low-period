---
title: "API 领取流程的速率限制与中断机制"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - code-pattern
  - rate-limiting
  - async-flow-control
---

# API 领取流程的速率限制与中断机制

使用 STATE.running 防止并发，STATE.stopRequested 支持外部中断，每次成功领取后 sleep(300ms) 限速，try-catch 包裹单次请求以隔离失败，最终在 finally 中重置 running 状态。

- 依据：claimViaApi 中的 STATE 标志位、sleep(300)、for 循环内 try-catch 与 finally 重置
- 来源：[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]
