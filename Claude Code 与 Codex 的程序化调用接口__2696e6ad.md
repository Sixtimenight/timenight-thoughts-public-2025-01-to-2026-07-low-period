---
title: "Claude Code 与 Codex 的程序化调用接口"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 151-450"
tags:
  - ai-chat
  - tooling
  - verifiable
---

# Claude Code 与 Codex 的程序化调用接口

Claude Code 支持 `claude -p` 非交互运行，配合 `--output-format stream-json` 可持续输出 JSON 事件流，并能区分子 Agent 消息。Codex 支持 `codex exec --json`，标准输出生成 JSONL 事件流，涵盖任务开始、执行步骤、工具事件、完成与报错。两者都适合被外部程序逐行读取并做可视化过程展示。

- 依据：untrusted_transcript 中对 claude -p 和 codex exec --json 的接口描述
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
