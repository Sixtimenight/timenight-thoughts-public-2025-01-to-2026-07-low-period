---
title: "Codex 高频写盘 Bug 的自救方法框架"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3|OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3]]"
source_range: "lines 1-84"
tags:
  - ai-chat
  - workaround
  - sqlite
  - needs-verification
---

# Codex 高频写盘 Bug 的自救方法框架

1. 用提示词让 Codex 自行检测是否在高频写盘；2. 确认后先备份数据；3. 使用 SQLite trigger 拦截日志写入；4. 使用 checkpoint/truncate 清理 WAL 文件，阻止其继续膨胀。这是一套通用的 SQLite 写保护与日志管理思路，可迁移到其他类似场景。

- 依据：untrusted_transcript 中 Claude 摘要列出的四步自救方法
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3|OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3]]
