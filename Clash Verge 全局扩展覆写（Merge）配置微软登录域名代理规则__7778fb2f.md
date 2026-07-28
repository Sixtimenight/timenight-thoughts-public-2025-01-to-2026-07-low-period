---
title: "Clash Verge 全局扩展覆写（Merge）配置微软登录域名代理规则"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/微软账号登录问题__9abec510-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/微软账号登录问题__9abec510-f|微软账号登录问题__9abec510-f]]"
source_range: "lines 1-268"
tags:
  - ai-chat
  - clash
  - config
  - proxy-rules
---

# Clash Verge 全局扩展覆写（Merge）配置微软登录域名代理规则

使用 Clash Verge 的「全局扩展覆写配置」Merge 功能，在编辑器中添加 `prepend-rules`，将微软登录相关域名强制路由到代理分组，避免修改订阅配置（更新会被覆盖）。配置示例：`prepend-rules:` 下添加 `DOMAIN-SUFFIX,login.microsoft.com,代理组名` 等规则，保存后重启内核生效。

- 依据：对话中 Claude 给出最终解决方案，使用 prepend-rules 将 login.microsoft.com、login.live.com、login.microsoftonline.com、ms-sso.copilot.microsoft.com 路由到「良心云」代理组
- 来源：[[10-思考/AI对话归档/10-对话/Claude/微软账号登录问题__9abec510-f|微软账号登录问题__9abec510-f]]
