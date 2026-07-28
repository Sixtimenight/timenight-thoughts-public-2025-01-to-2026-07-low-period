---
title: "Clash Verge 覆写机制可能不生效，需直接编辑订阅原始 YAML"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3|网站代理规则配置问题__c1ac8fc4-3]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - clash-verge
  - proxy
  - troubleshooting
  - needs-verification
---

# Clash Verge 覆写机制可能不生效，需直接编辑订阅原始 YAML

在 Clash Verge 中，全局覆写（prepend-rules override）和订阅级扩展覆写（Rules Override）可能无法将规则真正注入到活跃规则列表中。验证方法：去「规则」页面确认自定义条目是否出现。若未出现，说明覆写未生效。解决方案是直接编辑订阅的原始 YAML 文件，在 `rules:` 块顶部插入规则条目。

- 依据：对话中用户尝试了全局覆写和订阅级覆写两种方式，在「规则」页面确认自定义条目均未出现，最终通过直接编辑订阅原始 YAML 文件解决。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3|网站代理规则配置问题__c1ac8fc4-3]]
