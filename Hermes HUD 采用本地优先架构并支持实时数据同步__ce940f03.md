---
title: "Hermes HUD 采用本地优先架构并支持实时数据同步"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/推特与闲鱼：年轻人的两个平台__7d38fba7-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/推特与闲鱼：年轻人的两个平台__7d38fba7-9|推特与闲鱼：年轻人的两个平台__7d38fba7-9]]"
source_range: "lines 301-330"
tags:
  - ai-chat
---

# Hermes HUD 采用本地优先架构并支持实时数据同步

基于 Python 3.11 和 FastAPI 构建后端，React/Vite 构建前端，通过 watchfiles 监听文件变化并经 WebSocket 广播更新。

- 依据：tech stack 为 Python 3.11, FastAPI, React, Vite, SWR, WebSocket, watchfiles，且 watchfiles-based file watcher 机制
- 来源：[[10-思考/AI对话归档/10-对话/Claude/推特与闲鱼：年轻人的两个平台__7d38fba7-9|推特与闲鱼：年轻人的两个平台__7d38fba7-9]]
