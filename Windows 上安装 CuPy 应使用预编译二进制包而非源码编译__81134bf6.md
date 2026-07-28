---
title: "Windows 上安装 CuPy 应使用预编译二进制包而非源码编译"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/Collecting cupy==13.4.1_ Downlo__2876e6bb-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/Collecting cupy==13.4.1_ Downlo__2876e6bb-b|Collecting cupy==13.4.1_ Downlo__2876e6bb-b]]"
source_range: "lines 1-255"
tags:
  - ai-chat
  - cupy
  - windows
  - pip
---

# Windows 上安装 CuPy 应使用预编译二进制包而非源码编译

在 Windows 上通过 pip 安装 CuPy 时，若从源码构建会因缺少 Microsoft Visual C++ 构建工具和 CUDA 头文件而失败。推荐使用 `cupy-cuda12x` 这类预编译包名来安装对应 CUDA 版本的二进制 wheel，避免编译步骤。错误日志中明确提示 "building from source is NOT recommended" 并建议使用二进制包。

- 依据：untrusted_transcript 中 DeepSeek 节点 2 的思考过程建议使用 cupy-cuda12x 代替 cupy==13.4.1，并指出 Windows 上源码编译需要 Visual C++ Build Tools
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/Collecting cupy==13.4.1_ Downlo__2876e6bb-b|Collecting cupy==13.4.1_ Downlo__2876e6bb-b]]
