---
title: "优先使用 --user 标志而非 sudo 进行 pip 安装"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/Install Matplotlib Using Pip Guide__ad61d20d-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/Install Matplotlib Using Pip Guide__ad61d20d-a|Install Matplotlib Using Pip Guide__ad61d20d-a]]"
source_range: "lines 1-95"
tags:
  - ai-chat
---

# 优先使用 --user 标志而非 sudo 进行 pip 安装

在 Linux/macOS 上遇到权限拒绝时，pip install --user matplotlib 是更安全的用户级安装方式。系统级安装可能破坏系统包管理一致性，应尽量避免。

- 依据：Transcript step 2: Linux/macOS permission denied section
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/Install Matplotlib Using Pip Guide__ad61d20d-a|Install Matplotlib Using Pip Guide__ad61d20d-a]]
