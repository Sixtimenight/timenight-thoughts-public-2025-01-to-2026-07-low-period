---
title: "选择云服务器而非本地安装来运行 Hermes"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/WSL2安装到D盘__a2e94e8b-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/WSL2安装到D盘__a2e94e8b-f|WSL2安装到D盘__a2e94e8b-f]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - infrastructure-decision
---

# 选择云服务器而非本地安装来运行 Hermes

用户从 WSL2 安装、双系统引导，最终转向购买云服务器。原因是 Hermes 仅编排 agent 并调用外部 API，不依赖本地 GPU 或计算资源，因此无需在本地安装 Linux。已有 RackNerd VPS 运行代理但内存不足，需新购服务器。

- 依据：对话从 WSL2 安装开始，经双系统方案，最终转向云服务器购买。Hermes 定义为 agent 编排框架，仅调用外部 API，不本地运行模型。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/WSL2安装到D盘__a2e94e8b-f|WSL2安装到D盘__a2e94e8b-f]]
