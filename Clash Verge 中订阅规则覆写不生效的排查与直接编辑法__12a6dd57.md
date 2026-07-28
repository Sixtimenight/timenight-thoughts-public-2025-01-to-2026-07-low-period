---
title: "Clash Verge 中订阅规则覆写不生效的排查与直接编辑法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3|网站代理规则配置问题__c1ac8fc4-3]]"
source_range: "lines 301-457"
tags:
  - ai-chat
  - clash-verge
  - proxy-config
  - troubleshooting
---

# Clash Verge 中订阅规则覆写不生效的排查与直接编辑法

全局扩展覆写和订阅级别覆写是两个不同的配置层级，修改全局覆写可能不会影响当前激活的订阅。排查顺序：先确认订阅右键菜单中是否有「编辑扩展配置」（订阅级别覆写），若仍不生效则直接编辑订阅原始 YAML 文件。在订阅页面右键订阅 → 编辑文件，找到 `rules:` 段落在顶部插入规则，保存即生效，不经过任何覆写机制。

- 依据：对话中 Claude 指出全局覆写与订阅覆写是不同东西，并建议直接编辑订阅 YAML 文件作为最直接的生效方式。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/网站代理规则配置问题__c1ac8fc4-3|网站代理规则配置问题__c1ac8fc4-3]]
