---
title: "DOM 元素尺寸与文本双重过滤的卡片提取"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - code-pattern
  - dom-scraping
  - heuristic-filtering
---

# DOM 元素尺寸与文本双重过滤的卡片提取

从可见的 div/article/section/a/button 中筛选包含特定文本（如 CUBER 待铸造）且尺寸在 180-500px 宽、120-500px 高范围内的元素，再排除纯数字、进度条、状态标签等噪声行，取首行作为标题。

- 依据：loadMintableTasksFromDom 中的 querySelectorAll + getBoundingClientRect + innerText 过滤链
- 来源：[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]
