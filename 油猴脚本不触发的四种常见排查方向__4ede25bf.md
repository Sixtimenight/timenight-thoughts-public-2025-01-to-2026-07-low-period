---
title: "油猴脚本不触发的四种常见排查方向"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - tampermonkey
  - troubleshooting
  - checklist
---

# 油猴脚本不触发的四种常见排查方向

1. 页面是 SPA，URL 变化不触发脚本重运行，需监听路由变化；2. `@run-at` 时机不对，目标元素异步渲染时尚不存在，可改用 `document-start` 或 `waitForElement`；3. 代理配置问题，若页面需代理才能加载，需确认 Clash TUN 模式开启；4. 网站 CSP 拦截油猴扩展，需检查浏览器控制台是否有 Content Security Policy 相关报错。

- 依据：Claude 在消息 4 中列出四个常见原因：SPA 路由、@run-at 时机、代理前置、CSP 拦截
- 来源：[[10-思考/AI对话归档/10-对话/Claude/油猴脚本未触发问题__dc4b8f6e-2|油猴脚本未触发问题__dc4b8f6e-2]]
