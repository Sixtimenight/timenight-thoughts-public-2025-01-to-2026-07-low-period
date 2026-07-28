---
title: "轻量技术栈选型：Streamlit + asyncio + Ling API"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/蚂蚁百灵 Ling-3.0-flash__8cb01ce36e.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/蚂蚁百灵 Ling-3.0-flash__8cb01ce36e|蚂蚁百灵 Ling-3.0-flash__8cb01ce36e]]"
source_range: "lines 2101-2400"
tags:
  - ai-chat
  - tech-stack
  - rapid-prototyping
---

# 轻量技术栈选型：Streamlit + asyncio + Ling API

为快速落地 Demo，推荐使用 Streamlit（前端）+ Python（后端）+ asyncio（并发）+ Ling-3.0-flash API 的最小技术组合，避免 Dify、多智能体框架或数据库。项目结构包含 app.py、pipeline.py、prompts.py、validators.py、exporters.py 五个核心模块。

- 依据：Transcript 明确列出技术选型理由和项目目录结构，强调'不需要数据库，也不需要用户系统'。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/蚂蚁百灵 Ling-3.0-flash__8cb01ce36e|蚂蚁百灵 Ling-3.0-flash__8cb01ce36e]]
