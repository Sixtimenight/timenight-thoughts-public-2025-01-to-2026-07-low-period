---
title: "Python转C++的常规开发流程"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/Python转C++优化与封装指南__6cbf4709-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/Python转C++优化与封装指南__6cbf4709-8|Python转C++优化与封装指南__6cbf4709-8]]"
source_range: "lines 1-227"
tags:
  - ai-chat
  - workflow
  - optimization
---

# Python转C++的常规开发流程

标准流程为Python原型开发 -> 性能分析 -> 关键代码转C++ -> pybind11封装 -> Python调用。优先转换热点函数并保持Python接口不变，实现增量迁移。

- 依据：Transcript outlines the standard workflow and recommends incremental migration by profiling hotspots first.
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/Python转C++优化与封装指南__6cbf4709-8|Python转C++优化与封装指南__6cbf4709-8]]
