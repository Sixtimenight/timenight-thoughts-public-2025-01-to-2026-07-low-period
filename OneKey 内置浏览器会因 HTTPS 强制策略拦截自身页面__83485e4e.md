---
title: "OneKey 内置浏览器会因 HTTPS 强制策略拦截自身页面"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OneKey钱包连接HTTPS限制问题__c2a8a1c1-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OneKey钱包连接HTTPS限制问题__c2a8a1c1-d|OneKey钱包连接HTTPS限制问题__c2a8a1c1-d]]"
source_range: "lines 1-116"
tags:
  - ai-chat
  - troubleshooting
  - onekey
  - https
---

# OneKey 内置浏览器会因 HTTPS 强制策略拦截自身页面

OneKey 内置浏览器强制 HTTPS-only 策略，可能把自身域名（app.onekey.so）的 HTTP 请求拦截，导致钱包连接失败。解法是换用系统浏览器（Safari/Chrome）通过 WalletConnect 连接，或改用桌面端客户端。

- 依据：Claude 在对话中识别出内置浏览器的 HTTPS 限制是钱包连接错误的根因，并建议换外部浏览器或桌面端。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OneKey钱包连接HTTPS限制问题__c2a8a1c1-d|OneKey钱包连接HTTPS限制问题__c2a8a1c1-d]]
