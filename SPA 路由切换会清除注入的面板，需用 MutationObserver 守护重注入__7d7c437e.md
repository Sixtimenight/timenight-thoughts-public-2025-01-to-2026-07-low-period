---
title: "SPA 路由切换会清除注入的面板，需用 MutationObserver 守护重注入"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]"
source_range: "lines 1201-1313"
tags:
  - ai-chat
---

# SPA 路由切换会清除注入的面板，需用 MutationObserver 守护重注入

单页应用（SPA）在路由切换时会替换 body 内容，导致脚本注入的面板消失。通过 MutationObserver 监听 body 的 DOM 变化，可以检测到路由变更并自动重新注入面板，同时恢复铸造队列。

- 依据：脚本本身写得很完整，问题出在 SPA 路由不触发页面重载... 面板被 SPA 框架重新渲染时清除掉... 加一个 MutationObserver 持续守护面板...
- 来源：[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]
