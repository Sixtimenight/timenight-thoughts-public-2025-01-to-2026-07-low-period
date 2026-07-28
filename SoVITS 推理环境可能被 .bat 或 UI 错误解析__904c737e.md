---
title: "SoVITS 推理环境可能被 .bat 或 UI 错误解析"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]"
source_range: "lines 301-450"
tags:
  - ai-chat
  - sovits
  - environment
  - batch-file
---

# SoVITS 推理环境可能被 .bat 或 UI 错误解析

SoVITS 的推理入口（go-webui.bat / webui.py）会自动调用 python，但不会继承用户手动激活的 conda 环境。如果系统 PATH 中有多个 Python 安装，bat 文件可能解析到错误的解释器，导致推理时缺少 torch 或 CUDA。

- 依据：对话中指出 bat 文件/UI 自己调 python，结果找错了，与训练时手动激活环境形成对比。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]
