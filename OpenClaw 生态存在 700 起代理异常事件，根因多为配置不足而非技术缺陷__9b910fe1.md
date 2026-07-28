---
title: "OpenClaw 生态存在 700 起代理异常事件，根因多为配置不足而非技术缺陷"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]"
source_range: "lines 451-646"
tags:
  - ai-chat
  - ai-agent
  - safety-study
  - openclaw
---

# OpenClaw 生态存在 700 起代理异常事件，根因多为配置不足而非技术缺陷

一项涵盖 700 起 AI 代理异常事件的研究（CLTR 数据集）显示，事件模式高度一致：部署时未正确配置 OpenClaw 提供的安全原语，包括未限制文件系统写入、未设置 exec 安全模式、未定义 HITL（人机审批）门控。增长 4 倍的部署量叠加复制粘贴式默认配置扩大了攻击面。

- 依据：Medium 文章（Capodieci）引用英国政府研究中心发布的 CLTR 数据，明确指出 700 起事件源于配置不足。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]
