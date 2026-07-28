---
title: "多 Agent 并行操作应使用 Git Worktree 隔离"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 151-450"
tags:
  - ai-chat
  - engineering
  - reusable
---

# 多 Agent 并行操作应使用 Git Worktree 隔离

让多个 Agent 同时修改同一工作目录会导致文件冲突、重复修改和不可追溯问题。正确做法是为每个 Agent 创建独立的 Git worktree（如 worktree-codex、worktree-claude、worktree-workbuddy），协调器最后查看 diff、运行测试再选择合并。

- 依据：untrusted_transcript 中关于 Git worktree 隔离的建议
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
