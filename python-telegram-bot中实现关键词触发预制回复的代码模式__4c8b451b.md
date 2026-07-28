---
title: "python-telegram-bot中实现关键词触发预制回复的代码模式"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]"
source_range: "lines 1801-2100"
tags:
  - ai-chat
  - code-pattern
  - python-telegram-bot
---

# python-telegram-bot中实现关键词触发预制回复的代码模式

在handle函数中通过字典或if-else判断消息关键词，匹配时返回预写好的回复内容，否则调用LLM API正常响应。示例：在message.text中检测'pokrovsk'、'波克罗夫斯克'或'监控'等触发词，返回预存的简报字符串。这种方式可以让Bot看起来像自动抓取了信息并整理成简报。

- 依据：Claude 108提供了具体的handle函数修改代码，包含关键词匹配和预制回复的完整实现示例
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]
