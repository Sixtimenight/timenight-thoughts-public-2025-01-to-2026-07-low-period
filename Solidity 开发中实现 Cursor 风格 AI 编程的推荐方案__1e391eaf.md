---
title: "Solidity 开发中实现 Cursor 风格 AI 编程的推荐方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Remix IDE集成第三方AI API__799cdcd6-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Remix IDE集成第三方AI API__799cdcd6-8|Remix IDE集成第三方AI API__799cdcd6-8]]"
source_range: "lines 1-109"
tags:
  - ai-chat
  - solidity
  - cursor
  - hardhat
  - foundry
---

# Solidity 开发中实现 Cursor 风格 AI 编程的推荐方案

推荐使用 Cursor + Hardhat/Foundry + Juan Blanco Solidity 插件组合：1. Cursor 安装 Hardhat/Foundry 环境；2. 安装 Juan Blanco 的 Solidity 插件；3. 在 Cursor 中完成 AI 补全和对话式改代码；4. 用 Hardhat/Foundry CLI 编译部署。此组合比 Remix + 第三方 AI 拼接更顺滑。

- 依据：Claude 在消息 019dcfe6-462d-7e39-b516-01258a19be91 中推荐此方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Remix IDE集成第三方AI API__799cdcd6-8|Remix IDE集成第三方AI API__799cdcd6-8]]
