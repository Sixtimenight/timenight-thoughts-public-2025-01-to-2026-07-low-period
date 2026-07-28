---
title: "torch 不可用时，上层问题都是伪问题"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]"
source_range: "lines 301-450"
tags:
  - ai-chat
  - diagnostics
  - torch
  - cuda
---

# torch 不可用时，上层问题都是伪问题

如果 torch 无法 import 或 torch.cuda.is_available() 返回 False，那么无论推理脚本报什么错，根因都是 Python 环境缺少 torch/CUDA，而不是 SoVITS 本身、模型文件或配置的问题。应先确认基础依赖再排查上层。

- 依据：对话中用「没发动机的车」比喻：发动机（torch）没了，其他全都是假问题。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]
