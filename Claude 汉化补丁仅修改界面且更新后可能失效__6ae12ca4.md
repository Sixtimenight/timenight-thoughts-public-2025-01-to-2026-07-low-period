---
title: "Claude 汉化补丁仅修改界面且更新后可能失效"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Claude汉化补丁安装指南__d13adf3fa4.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Claude汉化补丁安装指南__d13adf3fa4|Claude汉化补丁安装指南__d13adf3fa4]]"
source_range: "lines 1-100"
tags:
  - ai-chat
  - claude
  - warning
---

# Claude 汉化补丁仅修改界面且更新后可能失效

汉化补丁仅修改 Claude Desktop 的 app 资源文件，不修改服务器语言或模型请求逻辑，因此无法用于 API 配置。Claude 更新后可能恢复英文，需重新打补丁。Claude Code（命令行）的汉化方式与 Desktop 不同。

- 依据：片段中明确指出补丁不改 API 逻辑、更新后可能失效、Claude Code 与 Desktop 不同
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Claude汉化补丁安装指南__d13adf3fa4|Claude汉化补丁安装指南__d13adf3fa4]]
