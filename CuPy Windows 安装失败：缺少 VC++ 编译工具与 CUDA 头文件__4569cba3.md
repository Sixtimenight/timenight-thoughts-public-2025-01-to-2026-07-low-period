---
title: "CuPy Windows 安装失败：缺少 VC++ 编译工具与 CUDA 头文件"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/CuPy安装失败原因及解决方案__2967f847-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/CuPy安装失败原因及解决方案__2967f847-f|CuPy安装失败原因及解决方案__2967f847-f]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - cupy
  - windows
  - build-tools
---

# CuPy Windows 安装失败：缺少 VC++ 编译工具与 CUDA 头文件

从源码编译 CuPy 时，Windows 平台需要 Microsoft Visual C++ 14.0 或更高版本（通过 Visual Studio Build Tools 安装），同时 CUDA Toolkit 必须完整安装且头文件路径可被识别。若缺少 cuda.h、cublas_v2.h 等头文件，需重新安装 CUDA Toolkit 或检查环境变量。

- 依据：对话中 CuPy 编译报错提示 'Microsoft Visual C++ 14.0 or greater is required' 且 'Include files not found: cuda.h, cublas_v2.h 等'
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/CuPy安装失败原因及解决方案__2967f847-f|CuPy安装失败原因及解决方案__2967f847-f]]
