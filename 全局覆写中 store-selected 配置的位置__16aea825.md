---
title: "全局覆写中 store-selected 配置的位置"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - clash
  - proxy
  - profile
---

# 全局覆写中 store-selected 配置的位置

profile.store-selected: true 应放在全局覆写文件的顶层，与 dns 和 prepend-rules 同级，直接替换覆写全部内容后保存即可。

- 依据：Claude 14 给出完整配置示例，profile 块放在最顶部，与 dns、prepend-rules 同级
- 来源：[[10-思考/AI对话归档/10-对话/Claude/全局覆写格式不匹配问题__2ffa8d4b-6|全局覆写格式不匹配问题__2ffa8d4b-6]]
