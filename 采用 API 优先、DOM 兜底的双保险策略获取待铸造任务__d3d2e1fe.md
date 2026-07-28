---
title: "采用 API 优先、DOM 兜底的双保险策略获取待铸造任务"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - error-handling
  - dom-scraping
---

# 采用 API 优先、DOM 兜底的双保险策略获取待铸造任务

脚本首先尝试通过 loadMintableTasks 接口获取任务列表；若接口调用失败或返回空，则回退到展开所有"显示全部"区域后，通过 loadMintableTasksFromDom 解析 DOM 提取任务。

- 依据：loadMintableTasks、catch 块转 DOM 兜底、expandAllSections、loadMintableTasksFromDom
- 来源：[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]
