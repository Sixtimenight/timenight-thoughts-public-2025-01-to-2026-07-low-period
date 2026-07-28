---
title: "FusorComputationalModeling 的标准使用流程为克隆→编译→运行→可视化"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Fusor中子源代码__33f2e1d2ae.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Fusor中子源代码__33f2e1d2ae|Fusor中子源代码__33f2e1d2ae]]"
source_range: "lines 1-203"
tags:
  - ai-chat
  - needs-verification
---

# FusorComputationalModeling 的标准使用流程为克隆→编译→运行→可视化

流程包括：1) 安装 JDK 17+ 并配置 JAVA_HOME 与 PATH；2) git clone 仓库；3) 用 find + javac 批量编译所有 Java 源码到 bin 目录；4) 运行 java -cp bin FusorCompModeling.Main 并传入电压、网格分辨率、时间步长、总步数；5) 在 photos 目录查看输出图片，或使用 FusorVis（F#）进行进一步可视化。常见问题包括主类路径错误、内存溢出和缺少第三方依赖。

- 依据：untrusted_transcript 中 ChatGPT 4 给出的完整操作步骤及常见问题
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Fusor中子源代码__33f2e1d2ae|Fusor中子源代码__33f2e1d2ae]]
