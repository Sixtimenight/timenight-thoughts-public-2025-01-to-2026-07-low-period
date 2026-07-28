---
title: "Windows 更新或显卡驱动自动更新是 CUDA/Torch 断裂的高频原因"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - gpu
  - drivers
---

# Windows 更新或显卡驱动自动更新是 CUDA/Torch 断裂的高频原因

显卡驱动升级后 CUDA 版本对不上，会导致 PyTorch 失效，进而让所有依赖 CUDA 的 AI 项目（SoVITS / Stable Diffusion / RVC 等）同时挂掉。这是 SoVITS 用户最常见的踩雷方式之一，表现为“昨天还能用，今天全挂”。

- 依据：对话中 ChatGPT 列出“Windows 更新 / 显卡驱动自动更新”为高频死因第一条，并指出其现象是所有 AI 项目一起挂。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]
