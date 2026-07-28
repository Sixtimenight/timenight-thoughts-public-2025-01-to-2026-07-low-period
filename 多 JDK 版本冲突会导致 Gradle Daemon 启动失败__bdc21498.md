---
title: "多 JDK 版本冲突会导致 Gradle Daemon 启动失败"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/找一下gensourceswithvineflower和grad__486b3700-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/找一下gensourceswithvineflower和grad__486b3700-e|找一下gensourceswithvineflower和grad__486b3700-e]]"
source_range: "lines 1-271"
tags:
  - ai-chat
  - gradle
  - troubleshooting
---

# 多 JDK 版本冲突会导致 Gradle Daemon 启动失败

检查 Java 环境变量，确保只安装一个 JDK 版本，或删除多余的 JDK；若 JDK 路径中误加了 jre，需删除 tool.jar 或调整路径。

- 依据：搜索结果（网页3、网页2）讨论了多个 JDK 版本导致的问题，并提到 JDK 路径中误加 jre 导致路径不一致的案例。
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/找一下gensourceswithvineflower和grad__486b3700-e|找一下gensourceswithvineflower和grad__486b3700-e]]
