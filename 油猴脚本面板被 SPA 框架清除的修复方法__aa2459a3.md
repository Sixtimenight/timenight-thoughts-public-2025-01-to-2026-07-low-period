---
title: "油猴脚本面板被 SPA 框架清除的修复方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - tampermonkey
  - spa
  - dom-persistence
  - userscript
---

# 油猴脚本面板被 SPA 框架清除的修复方法

SPA 框架在重新渲染时会清除注入到 `document.body` 的自定义面板元素。需要实现 `guardPanel()` 函数持续检测面板是否存在，若消失则重新注入；同时将面板状态持久化到 `localStorage`，使页面刷新后能恢复面板和铸造队列。

- 依据：Claude 摘要指出面板在 SPA 重渲染时被清除，提供了 guardPanel() 持久化注入和 onRouteChange() 队列恢复方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]
