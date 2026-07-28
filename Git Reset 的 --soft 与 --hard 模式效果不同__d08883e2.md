---
title: "Git Reset 的 --soft 与 --hard 模式效果不同"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/中文的可以吗__2d6c0876b4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/中文的可以吗__2d6c0876b4|中文的可以吗__2d6c0876b4]]"
source_range: "lines 1-92"
tags:
  - ai-chat
  - git
---

# Git Reset 的 --soft 与 --hard 模式效果不同

`--soft` 模式回退提交记录但保留代码改动，而 `--hard` 模式会同时回退记录并丢弃本地代码，因此后者需要谨慎使用。两者适用于不同的回退场景。

- 依据：AI 解释 Reset 的 `--soft` 和 `--hard` 区别
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/中文的可以吗__2d6c0876b4|中文的可以吗__2d6c0876b4]]
