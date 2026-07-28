---
title: "路由变化检测需比对 href 并延迟执行以等待 SPA 渲染完成"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]"
source_range: "lines 1201-1313"
tags:
  - ai-chat
---

# 路由变化检测需比对 href 并延迟执行以等待 SPA 渲染完成

检测路由变化不能仅依赖事件，而应比对 `location.href` 的变化。由于 SPA 渲染有延迟，需要在检测到 href 变化后使用 `setTimeout` 延迟执行面板守护和队列恢复逻辑，确保 DOM 更新完毕后再操作。

- 依据：onRouteChange() { if (location.href === lastHref) return; lastHref = location.href; setTimeout(guardPanel, 800); setTimeout(() => resumeMintQueueIfNeeded(), 1500); }
- 来源：[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]
