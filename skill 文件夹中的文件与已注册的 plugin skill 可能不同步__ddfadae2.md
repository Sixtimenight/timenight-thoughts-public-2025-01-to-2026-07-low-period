---
title: "skill 文件夹中的文件与已注册的 plugin skill 可能不同步"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/招聘岗位自动化搜索__de41928aa7.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/招聘岗位自动化搜索__de41928aa7|招聘岗位自动化搜索__de41928aa7]]"
source_range: "lines 901-1196"
tags:
  - ai-chat
  - tooling
  - plugin-registry
  - needs-verification
---

# skill 文件夹中的文件与已注册的 plugin skill 可能不同步

本地 skill 文件夹里存在的能力，不一定已注册为当前会话可调用的 plugin skill。ChatGPT 只能通过 `api_tool` 查看已注册的插件列表，无法直接扫描本机 `/skills` 目录。因此用户声称 `agent-reach` 在 skill 文件夹内，但 ChatGPT 在注册表中查不到它，这两种情况可以并存。

- 依据：ChatGPT 明确指出 `skills://plugins/agent-reach` 未定义，但承认无法扫描本机 skill 目录
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/招聘岗位自动化搜索__de41928aa7|招聘岗位自动化搜索__de41928aa7]]
