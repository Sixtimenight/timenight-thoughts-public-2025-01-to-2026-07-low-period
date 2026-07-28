---
title: "S_Glow/辉光会对整帧画面发光，无法只针对Alpha边缘描边"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Vegas视频缩放加边框__edde5a7edc.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Vegas视频缩放加边框__edde5a7edc|Vegas视频缩放加边框__edde5a7edc]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - vegas
  - sapphire
  - alpha-compositing
---

# S_Glow/辉光会对整帧画面发光，无法只针对Alpha边缘描边

Sapphire的S_Glow是对整张画面亮度做发光处理，即便素材透明，也会对不透明区域和透明背景都做发光，因此无法只在Alpha边缘生成硬描边。S_EdgeDetect也会把内部细节都检测出来，不是外描边。MatteOps/Alpha Expand在当前版本找不到。

- 依据：ChatGPT 20解释了S_Glow是对整个画面发光而非仅Alpha边缘，并说明S_EdgeDetect和MatteOps的局限性。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Vegas视频缩放加边框__edde5a7edc|Vegas视频缩放加边框__edde5a7edc]]
