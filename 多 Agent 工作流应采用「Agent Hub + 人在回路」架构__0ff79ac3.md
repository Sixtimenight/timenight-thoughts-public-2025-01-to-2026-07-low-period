---
title: "多 Agent 工作流应采用「Agent Hub + 人在回路」架构"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 1351-1650"
tags:
  - ai-chat
  - multi-agent
  - architecture
---

# 多 Agent 工作流应采用「Agent Hub + 人在回路」架构

Codex 负责规划，Claude Code / WorkBuddy 作为执行节点，所有 Agent 之间的消息都经过一个可视化的消息中转中心，由人类审核、修改、批准后再转发。核心原则是：Codex 只建议发送，不直接调用执行器；人类拥有最终控制权。

- 依据：untrusted_transcript 中反复强调 Codex 与 Claude Code 之间应插入消息队列和人工审批层，而非直接调用，并建议将 Agent Hub 作为项目核心。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
