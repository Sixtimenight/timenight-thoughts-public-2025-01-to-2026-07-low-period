---
title: "SoVITS 是科研代码而非安装软件，对 Python 生态版本高度敏感"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - sovits
  - best-practice
---

# SoVITS 是科研代码而非安装软件，对 Python 生态版本高度敏感

SoVITS 系列不是传统意义上的安装软件，而是科研代码，极度依赖 Python 生态，对 CUDA / Torch 版本非常敏感，一次系统更新或 pip 操作就可能破坏整个环境。处理方式应为用 conda 创建独立环境并严格按官方 README 指定版本安装，而非随意 pip install。

- 依据：对话中 ChatGPT 明确指出“SoVITS 系列不是‘安装软件’，而是‘科研代码’”，并建议用 conda create -n sovits python=3.9 建立干净环境。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]
