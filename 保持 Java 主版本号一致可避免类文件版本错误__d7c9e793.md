---
title: "保持 Java 主版本号一致可避免类文件版本错误"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/Java 与 javac 版本怎么查看__9bb788f2e7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/Java 与 javac 版本怎么查看__9bb788f2e7|Java 与 javac 版本怎么查看__9bb788f2e7]]"
source_range: "lines 1-93"
tags:
  - ai-chat
---

# 保持 Java 主版本号一致可避免类文件版本错误

建议保持 `java` 和 `javac` 的主版本号一致（例如都是 17），以避免出现“类文件版本错误”（UnsupportedClassVersionError），即用高版本编译器编译的代码无法在低版本运行环境下运行。这是一个通用的开发最佳实践框架。

- 依据：Gemini 提供了小贴士，建议保持主版本号一致以避免 UnsupportedClassVersionError
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/Java 与 javac 版本怎么查看__9bb788f2e7|Java 与 javac 版本怎么查看__9bb788f2e7]]
