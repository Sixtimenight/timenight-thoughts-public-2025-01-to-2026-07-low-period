---
title: "Clash Verge 中 Apple 域名的策略组与节点切换方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/account.apple.com 网站无法加载__4d65b317-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/account.apple.com 网站无法加载__4d65b317-1|account.apple.com 网站无法加载__4d65b317-1]]"
source_range: "lines 1-77"
tags:
  - ai-chat
  - clash-verge
  - apple
  - proxy-configuration
---

# Clash Verge 中 Apple 域名的策略组与节点切换方法

在 Clash Verge 的订阅规则集中，Apple 相关域名通常归在 `Apple` 策略组内。若该策略组当前节点对苹果服务器连接不佳，可手动切换该组使用的节点（如从美国节点换到香港节点），或将该域名规则改为直连（Direct）绕过代理。

- 依据：Claude 建议在 Clash Verge 中将 account.apple.com 规则改为直连，或切换不同地区节点，并指出苹果域名在订阅规则集中属于 Apple 策略组。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/account.apple.com 网站无法加载__4d65b317-1|account.apple.com 网站无法加载__4d65b317-1]]
