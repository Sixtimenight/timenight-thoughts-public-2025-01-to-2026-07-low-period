---
title: "SoVITS-only 模式可省略参考音频"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]"
source_range: "lines 751-804"
tags:
  - ai-chat
  - sovits
  - voice-synthesis
---

# SoVITS-only 模式可省略参考音频

SoVITS-only（非 GPT）推理可以不需要参考音频，或仅使用 speaker id 即可运行。这是某些教程看起来不需要 ref 的原因。

- 依据：情况 A：他们用的是 SoVITS-only（非 GPT），可以不需要 ref，或只选 speaker id
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]
