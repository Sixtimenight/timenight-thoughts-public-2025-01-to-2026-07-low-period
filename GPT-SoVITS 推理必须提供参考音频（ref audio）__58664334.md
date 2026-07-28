---
title: "GPT-SoVITS 推理必须提供参考音频（ref audio）"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]"
source_range: "lines 451-750"
tags:
  - ai-chat
  - voice-synthesis
  - gpt-sovits
---

# GPT-SoVITS 推理必须提供参考音频（ref audio）

GPT-SoVITS 不是无条件 TTS，推理逻辑是「文本 + 参考音频 → 新语音」。当推理模式报错 `ValueError: ref_audio_path cannot be empty, when the reference audio is not set using set_ref_audio()` 时，说明没有在 WebUI 或代码中设置参考音频。修复方式是在 WebUI 中找到「参考音频 / Reference Audio」选项加载一个干净的 wav 文件（3-10 秒，无背景音乐），或代码调用 `tts_pipeline.set_ref_audio("xxx.wav")`。

- 依据：untrusted_transcript 第750行附近：ChatGPT 分析了 ref_audio_path cannot be empty 报错，指出 GPT-SoVITS 需要参考音频才能推理。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]
