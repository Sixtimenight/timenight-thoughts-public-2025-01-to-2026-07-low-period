---
title: "CuPy 推荐使用预编译二进制包而非源码编译"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/CuPy安装失败原因及解决方案__2967f847-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/CuPy安装失败原因及解决方案__2967f847-f|CuPy安装失败原因及解决方案__2967f847-f]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - cupy
  - installation
---

# CuPy 推荐使用预编译二进制包而非源码编译

CuPy 官方不建议从源码编译安装，推荐使用与 CUDA 版本匹配的预编译 wheel 包，如 `pip install cupy-cuda12x`（CUDA 12.x）、`cupy-cuda11x`（CUDA 11.x）。这可以避免 VC++ 编译器和环境变量配置的复杂性。

- 依据：错误信息中明确提示 'HINT: You are trying to build CuPy from source, which is NOT recommended for general use. Please consider using binary packages instead.'
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/CuPy安装失败原因及解决方案__2967f847-f|CuPy安装失败原因及解决方案__2967f847-f]]
