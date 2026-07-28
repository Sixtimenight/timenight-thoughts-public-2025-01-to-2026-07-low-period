---
title: "WebUI 参考音频缓存会随刷新丢失"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]"
source_range: "lines 751-804"
tags:
  - ai-chat
  - sovits
  - troubleshooting
---

# WebUI 参考音频缓存会随刷新丢失

WebUI 内部会缓存已设置的参考音频，但刷新页面或重启后缓存消失，导致用户误以为之前无需 ref 也能推理。

- 依据：情况 B：他们之前已经点过一次设置参考音频，WebUI 内部缓存了，你今天刷新/重启后缓存没了
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]
