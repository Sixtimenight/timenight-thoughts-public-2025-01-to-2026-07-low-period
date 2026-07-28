---
title: "YAML 规则带单引号与不带引号在 Clash 中等价"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - clash
  - yaml
  - proxy
---

# YAML 规则带单引号与不带引号在 Clash 中等价

Clash/Mihomo 的 YAML 解析器对带单引号和不带引号的规则字符串识别等价，订阅文件带引号是供应商习惯，全局覆写不带引号是编辑器默认风格，merge 后不会冲突。

- 依据：Claude 2 分析两张截图后得出结论：带不带单引号都能被正确识别为字符串，不会冲突
- 来源：[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]
