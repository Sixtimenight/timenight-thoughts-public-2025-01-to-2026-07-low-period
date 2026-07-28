---
title: "自建 VPS 排除了节点质量因素后应转向 DNS/路由/服务端排查"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OneKey钱包连接HTTPS限制问题__c2a8a1c1-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OneKey钱包连接HTTPS限制问题__c2a8a1c1-d|OneKey钱包连接HTTPS限制问题__c2a8a1c1-d]]"
source_range: "lines 1-116"
tags:
  - ai-chat
  - troubleshooting
  - networking
---

# 自建 VPS 排除了节点质量因素后应转向 DNS/路由/服务端排查

当自建 VPS 也出现白屏时，可排除节点质量差这一假设。此时应检查：代理规则是否把目标域名走直连（应走代理）、DNS 解析是否正常、或服务端本身存在故障/区域限制。

- 依据：用户告知使用自建 VPS 后，Claude 排除了节点质量，并引导检查代理规则和服务端可能性。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OneKey钱包连接HTTPS限制问题__c2a8a1c1-d|OneKey钱包连接HTTPS限制问题__c2a8a1c1-d]]
