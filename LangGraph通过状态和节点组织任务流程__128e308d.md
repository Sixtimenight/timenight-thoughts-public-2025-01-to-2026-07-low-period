---
title: "LangGraph通过状态和节点组织任务流程"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 2401-2439"
tags:
  - ai-chat
---

# LangGraph通过状态和节点组织任务流程

LangGraph将任务拆解为状态、节点和边，节点代表具体操作，边代表跳转，条件边根据状态选择下一步，中断机制允许暂停等待干预，检查点保存整体进度，线程ID区分不同会话。

- 依据：untrusted_transcript中定义State、Node、Edge、Conditional Edge、Interrupt、Command、Checkpointer、Thread ID
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
