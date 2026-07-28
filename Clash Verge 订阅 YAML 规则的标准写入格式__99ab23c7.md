---
title: "Clash Verge 订阅 YAML 规则的标准写入格式"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3|网站代理规则配置问题__c1ac8fc4-3]]"
source_range: "lines 301-457"
tags:
  - ai-chat
  - clash-verge
  - yaml-syntax
  - proxy-config
---

# Clash Verge 订阅 YAML 规则的标准写入格式

在订阅 YAML 文件的 `rules:` 段落顶部插入规则时，每条规则需用单引号包裹，格式为：`- 'DOMAIN-SUFFIX,域名,策略组'` 或 `- 'DOMAIN,域名,策略组'`。插入后保存文件即可生效，无需额外刷新或重启。

- 依据：对话中用户反馈单引号格式才对，Claude 确认并给出带单引号的 YAML 格式示例。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3|网站代理规则配置问题__c1ac8fc4-3]]
