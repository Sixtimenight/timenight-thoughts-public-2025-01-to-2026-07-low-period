---
title: "Clash 订阅 YAML 文件中规则条目需使用单引号格式"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3|网站代理规则配置问题__c1ac8fc4-3]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - clash-verge
  - yaml
  - subscription
  - needs-verification
---

# Clash 订阅 YAML 文件中规则条目需使用单引号格式

订阅原始 YAML 文件中的规则条目必须使用单引号包裹，格式为 `- 'DOMAIN-SUFFIX,moledao.io,良心云'`。双引号或无引号格式可能导致规则无法正确解析。该格式适用于在订阅 YAML 的 `rules:` 块顶部直接插入自定义规则。

- 依据：对话中用户指出'之前有人用单引号格式'，Claude 最终提供了单引号格式的规则条目用于插入订阅原始 YAML 文件。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3|网站代理规则配置问题__c1ac8fc4-3]]
