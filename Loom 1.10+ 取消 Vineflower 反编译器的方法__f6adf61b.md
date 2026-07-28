---
title: "Loom 1.10+ 取消 Vineflower 反编译器的方法"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/Loom取消Vineflower反编译器方法__0032bd08-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/Loom取消Vineflower反编译器方法__0032bd08-0|Loom取消Vineflower反编译器方法__0032bd08-0]]"
source_range: "lines 1-284"
tags:
  - ai-chat
  - fabric-loom
  - decompiler
  - gradle
---

# Loom 1.10+ 取消 Vineflower 反编译器的方法

1. 在 `build.gradle` 中移除或注释掉 `useVineflower = true` 配置，确保使用默认的 `genSources` 任务而非 `genSourceWithVineFlower`。2. 执行 `./gradlew clean genSources` 清理缓存并重新生成源码。3. 通过构建日志或反编译代码质量确认已切换回 CFR。Loom 从 1.4 版本起引入 Vineflower 作为可选反编译器，但默认仍使用 CFR，因此取消 Vineflower 实质上是恢复默认配置。

- 依据：DeepSeek 回答中关于 Loom 1.4+ Vineflower 配置与取消步骤的描述
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/Loom取消Vineflower反编译器方法__0032bd08-0|Loom取消Vineflower反编译器方法__0032bd08-0]]
