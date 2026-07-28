---
title: "评估大模型 Agent 能力应关注长工作流稳定性与工具调用准确率"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/蚂蚁百灵 Ling-3.0-flash__8cb01ce36e.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/蚂蚁百灵 Ling-3.0-flash__8cb01ce36e|蚂蚁百灵 Ling-3.0-flash__8cb01ce36e]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
---

# 评估大模型 Agent 能力应关注长工作流稳定性与工具调用准确率

Ling-3.0 的 Brief 指出，真正的 Agent 能力不在于长上下文，而在于能稳定执行几十轮的长任务（如看文档、改代码、运行、修 Bug），且不会陷入死循环。同时，RL 训练后的 Tool Calling 能保证 API 参数和 JSON 格式的准确性，这是企业级应用的关键指标。

- 依据：Brief 强调重点不是长上下文而是长任务，不会死循环，且 RL 训练后 API 参数基本不会乱填
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/蚂蚁百灵 Ling-3.0-flash__8cb01ce36e|蚂蚁百灵 Ling-3.0-flash__8cb01ce36e]]
