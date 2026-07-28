---
title: "Agent 典型循环模式：observe→think→choose_tool→execute→evaluate"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 1-150"
tags:
  - ai-chat
  - agent
  - architecture
---

# Agent 典型循环模式：observe→think→choose_tool→execute→evaluate

一个典型的 Agent 循环可以用 while 循环表示：每轮依次执行 observe()、think()、choose_tool()、execute()、evaluate()，直到任务完成。这种模式决定了 Agent 能否真正把事情做完，是现代 AI Agent 的通用架构基础。

- 依据：ChatGPT 2 给出了伪代码示例 while not task_finished: observe(); think(); choose_tool(); execute(); evaluate()
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
