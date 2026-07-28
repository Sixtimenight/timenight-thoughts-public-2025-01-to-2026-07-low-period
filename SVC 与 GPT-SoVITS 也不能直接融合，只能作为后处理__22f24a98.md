---
title: "SVC 与 GPT-SoVITS 也不能直接融合，只能作为后处理"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/RVC与GPT-SoVITS结合__75e82e07b7.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/RVC与GPT-SoVITS结合__75e82e07b7|RVC与GPT-SoVITS结合__75e82e07b7]]"
source_range: "lines 151-314"
tags:
  - ai-chat
  - voice-model
---

# SVC 与 GPT-SoVITS 也不能直接融合，只能作为后处理

和 RVC 一样，SVC 不能作为模型直接与 GPT-SoVITS 融合，只能作为后处理使用。典型流程是歌词先生成唱歌音频，再经 SVC 换为目标歌手音色，但现实中很少这样用，更多是 RVC 一步到位。

- 依据：untrusted_transcript 中说明 SVC 与 GPT-SoVITS 的关系与 RVC 相同，不能直接融合只能后处理，并指出现实中很少用 GPT-SoVITS + SVC。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/RVC与GPT-SoVITS结合__75e82e07b7|RVC与GPT-SoVITS结合__75e82e07b7]]
