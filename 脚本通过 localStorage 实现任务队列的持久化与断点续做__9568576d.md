---
title: "脚本通过 localStorage 实现任务队列的持久化与断点续做"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - state-management
  - persistence
---

# 脚本通过 localStorage 实现任务队列的持久化与断点续做

脚本将待铸造任务标题列表保存至 localStorage 中的 mintQueue 键。在恢复流程中读取该队列并逐个触发铸造，若铸造失败则重置当前状态，确保页面闪退或刷新后能从断点继续处理。

- 依据：saveMintQueue(queue)、restoreMintQueueIfNeeded、queue.tasks、queue.index、localStorage
- 来源：[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]
