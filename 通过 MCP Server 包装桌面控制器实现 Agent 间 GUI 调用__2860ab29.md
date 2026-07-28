---
title: "通过 MCP Server 包装桌面控制器实现 Agent 间 GUI 调用"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 151-450"
tags:
  - ai-chat
  - architecture
  - needs-verification
---

# 通过 MCP Server 包装桌面控制器实现 Agent 间 GUI 调用

Claude Code 本身不能天然控制另一个桌面应用，需要通过自定义 MCP Server 作为桥梁。MCP Server 内部调用 pywinauto 等工具实现 open_app、send_message、wait_until_finished、read_last_response、screenshot 等功能，再以 MCP 工具形式暴露给 Claude Code 调用。

- 依据：untrusted_transcript 中 MCP Server 包装 Desktop Controller 的设计模式
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
