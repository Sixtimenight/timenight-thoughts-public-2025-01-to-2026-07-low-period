---
title: "OpenAI Codex 存在高频写盘 Bug，可能耗尽 SSD 写入寿命"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3|OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3]]"
source_range: "lines 1-84"
tags:
  - ai-chat
  - hardware
  - bug
  - needs-verification
---

# OpenAI Codex 存在高频写盘 Bug，可能耗尽 SSD 写入寿命

Codex 在执行流式或长时间任务时，会以极高频率向 `~/.codex/logs_2.sqlite` 写入 TRACE 日志。消费级 SSD 有 TBW（总写入量）上限，这种不受控的高频写盘可能在数天或数周内耗尽寿命，导致硬盘损坏。该信息来源于社交媒体帖子及 Claude 对其的解读，尚未在官方渠道得到确认。

- 依据：untrusted_transcript 中 Claude 摘要及用户对话，提及 Codex 向 SQLite 文件高频写 TRACE 日志导致 SSD 磨损
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3|OpenAI Codex 高频写盘损伤硬件的bug__f489e580-3]]
