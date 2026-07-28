---
title: "RVC 与 GPT-SoVITS 不能直接合并，只能流水线组合"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/RVC与GPT-SoVITS结合__75e82e07b7.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/RVC与GPT-SoVITS结合__75e82e07b7|RVC与GPT-SoVITS结合__75e82e07b7]]"
source_range: "lines 151-314"
tags:
  - ai-chat
  - voice-model
---

# RVC 与 GPT-SoVITS 不能直接合并，只能流水线组合

RVC 是变声模型（语音→语音），GPT-SoVITS 是配音模型（文字→语音），两者网络结构和损失函数不同，不能像加载权重那样合并，只能做流水线式组合：GPT-SoVITS 先生成语音，RVC 再换音色。

- 依据：untrusted_transcript 中明确指出两者网络结构、损失函数都不一样，只能做流水线式组合，并给出 RVC 是语音→语音、GPT-SoVITS 是文字→语音的结论。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/RVC与GPT-SoVITS结合__75e82e07b7|RVC与GPT-SoVITS结合__75e82e07b7]]
