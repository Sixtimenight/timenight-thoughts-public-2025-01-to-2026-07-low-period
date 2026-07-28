---
title: "Script 模式订阅会绕过全局覆写和 Merge 配置"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - clash
  - proxy
  - script-vs-merge
  - needs-verification
---

# Script 模式订阅会绕过全局覆写和 Merge 配置

如果订阅是 Script 类型（JavaScript），它会完全接管配置生成，全局覆写的 prepend-rules 和 Merge 文件都会被绕过。验证方法是查看订阅编辑文件顶部是否有 //==UserScript== 或 .js 扩展名。

- 依据：Claude 8 指出 Script 模式会完全接管配置生成，绕过全局覆写；Claude 10 进一步确认 Script 完全自己生成最终配置
- 来源：[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]
