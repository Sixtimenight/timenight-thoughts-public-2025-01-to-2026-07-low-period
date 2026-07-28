---
title: "OpenClaw 安装需要 Node 22.16+ 或 Node 24"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - openclaw
  - installation
---

# OpenClaw 安装需要 Node 22.16+ 或 Node 24

安装命令为 `npm install -g openclaw@latest`，然后 `openclaw onboard --install-daemon` 引导配置。Ollama 方式可直接用 `ollama launch openclaw --model <model-name>` 跳过手动配置。对话中用户因 npm proxy（Clash Verge 未路由终端流量）、Node v24 兼容性 bug 和 512MB VPS 不足而安装失败。

- 依据：对话中 Claude 搜索结果及用户安装失败描述
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]
