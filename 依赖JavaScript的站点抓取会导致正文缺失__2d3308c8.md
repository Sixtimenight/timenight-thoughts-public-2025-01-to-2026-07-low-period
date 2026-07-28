---
title: "依赖JavaScript的站点抓取会导致正文缺失"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/视频真实性验证分析__c76aa8e4-5.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/视频真实性验证分析__c76aa8e4-5|视频真实性验证分析__c76aa8e4-5]]"
source_range: "lines 451-512"
tags:
  - ai-chat
  - data-extraction
---

# 依赖JavaScript的站点抓取会导致正文缺失

从非结构化网页元数据中提取文本时，若目标站点依赖JavaScript渲染且未执行，则抓取结果将仅包含浏览器兼容性提示而非实际内容。

- 依据：untrusted_transcript中三条knowledge对象的text字段均为'JavaScript is not available'等占位符
- 来源：[[10-思考/AI对话归档/10-对话/Claude/视频真实性验证分析__c76aa8e4-5|视频真实性验证分析__c76aa8e4-5]]
