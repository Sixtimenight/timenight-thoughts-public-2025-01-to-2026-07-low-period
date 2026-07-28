---
title: "Codex文件改动备份分会话日志和文件快照两类"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016|主对话完整版-32-消息31017-32016]]"
source_range: "lines 3901-4200"
tags:
  - ai-chat
  - codex
  - backup
  - file-recovery
---

# Codex文件改动备份分会话日志和文件快照两类

1. 会话变更日志记录改了什么：Windows在%USERPROFILE%\.codex\，macOS/Linux在~/.codex/，包含.sessions/YYYY/MM/DD/rollout-*.jsonl和history.jsonl，存储指令、文件路径、修改前后全文、diff、时间戳。2. 文件原始快照可恢复：内置自动备份目录~/.codex/backups/，项目级快照在./.codex-snapshots/（需手动/checkpoint）。3. IDE插件版（GitHub Copilot）不保存独立文件快照，依赖IDE自带本地历史（VS Code的.vscode/.history/或JetBrains Local History）。4. 所有备份100%存在本机，重装系统会全部丢失；config修改时自动生成.bak文件。

- 依据：消息31213中关于Codex备份的完整说明
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016|主对话完整版-32-消息31017-32016]]
