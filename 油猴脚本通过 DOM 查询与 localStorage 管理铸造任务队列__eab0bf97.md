---
title: "油猴脚本通过 DOM 查询与 localStorage 管理铸造任务队列"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - tampermonkey
  - automation
---

# 油猴脚本通过 DOM 查询与 localStorage 管理铸造任务队列

该脚本用于自动化网页上的“铸造 Cuber”任务流程。它通过 `getMintCards` 从 DOM 中提取待铸造任务卡片，并使用 `localStorage` 存储和读取队列状态 (`MINT_QUEUE_KEY`)。脚本通过 `STATE.running` 标志防止并发执行，确保任务按顺序处理。

- 依据：包含 getMintCards, saveMintQueue, loadMintQueue, STATE.running 等函数逻辑
- 来源：[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]
