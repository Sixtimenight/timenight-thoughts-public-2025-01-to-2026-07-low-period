---
title: "Docker 部署 Hermes 时需更改默认镜像存储位置"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/那它能不能装d盘__9a61abff22.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/那它能不能装d盘__9a61abff22|那它能不能装d盘__9a61abff22]]"
source_range: "lines 1-54"
tags:
  - ai-chat
  - docker
---

# Docker 部署 Hermes 时需更改默认镜像存储位置

Docker 部署可将工作空间挂载到 D 盘，但 Docker Desktop 默认的虚拟磁盘（镜像存放处）在 C 盘。若 C 盘空间告急，必须在 Docker 设置中将磁盘镜像位置改到 D 盘。

- 依据：Gemini 回复 Docker 部署方法及 C 盘坑点
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/那它能不能装d盘__9a61abff22|那它能不能装d盘__9a61abff22]]
