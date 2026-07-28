---
title: "Hermes 默认数据存储路径在 C 盘，需手动修改 .env 配置"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/那它能不能装d盘__9a61abff22.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/那它能不能装d盘__9a61abff22|那它能不能装d盘__9a61abff22]]"
source_range: "lines 1-54"
tags:
  - ai-chat
  - hermes
---

# Hermes 默认数据存储路径在 C 盘，需手动修改 .env 配置

Hermes 的本地记忆数据库（如 ChromaDB 或 SQLite）默认路径常指向 C 盘用户目录。若要确保所有数据（包括记忆）均存于 D 盘，必须在 `.env` 文件中手动修改 `STORAGE_DIR` 或 `MEMORY_PATH` 变量为 D 盘路径。

- 依据：Gemini 回复中关于避坑指南和 .env 配置的部分
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/那它能不能装d盘__9a61abff22|那它能不能装d盘__9a61abff22]]
