---
title: "OpenClaw 可以装在 D 盘而非必须 C 盘"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104|Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104]]"
source_range: "lines 1-48"
tags:
  - ai-chat
  - deployment
  - windows
---

# OpenClaw 可以装在 D 盘而非必须 C 盘

OpenClaw（AI 代理）并非必须安装在 C 盘。WSL 部署时默认虚拟磁盘在 C 盘，但可通过 `wsl --export` 导出再 `wsl --import` 到 D 盘迁移。原生部署则直接在 D 盘新建项目目录即可。

- 依据：Gemini 在对话中明确说明 OpenClaw 可装在 D 盘，并给出 WSL 迁移和原生部署两种方法
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104|Hermes，openclaw一定要装c盘吗？d盘不行吗？__59b5623104]]
