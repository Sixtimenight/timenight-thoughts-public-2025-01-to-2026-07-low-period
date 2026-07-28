---
title: "Loom 中 CFR 与 Vineflower 反编译器的默认行为"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/Loom取消Vineflower反编译器方法__0032bd08-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/Loom取消Vineflower反编译器方法__0032bd08-0|Loom取消Vineflower反编译器方法__0032bd08-0]]"
source_range: "lines 1-284"
tags:
  - ai-chat
  - fabric-loom
  - decompiler
  - default-behavior
---

# Loom 中 CFR 与 Vineflower 反编译器的默认行为

Loom 1.4 及以上版本将 Vineflower 作为可选反编译器引入，但默认反编译器仍为 CFR。`genSources` 任务使用 CFR，`genSourceWithVineFlower` 任务使用 Vineflower。若未显式启用 Vineflower，Loom 会自动使用 CFR。

- 依据：DeepSeek 回答中关于 Loom 默认反编译器为 CFR 的说明
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/Loom取消Vineflower反编译器方法__0032bd08-0|Loom取消Vineflower反编译器方法__0032bd08-0]]
