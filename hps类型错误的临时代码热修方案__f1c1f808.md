---
title: "hps类型错误的临时代码热修方案"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/GPT-SoVITS报错分析__2a09b4681d.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/GPT-SoVITS报错分析__2a09b4681d|GPT-SoVITS报错分析__2a09b4681d]]"
source_range: "lines 151-265"
tags:
  - ai-chat
  - code-fix
  - needs-verification
---

# hps类型错误的临时代码热修方案

可在inference_webui.py中对hps.data.sampling_rate进行防呆处理，通过isinstance判断hps是否为列表来安全取值。注意这是止血方案，非长期最佳实践。

- 依据：方案 3（彻底解决：代码热修）... 把 hps.data.sampling_rate 改成防呆写法... sr = hps[0].data.sampling_rate if isinstance(hps, list) else hps.data.sampling_rate
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/GPT-SoVITS报错分析__2a09b4681d|GPT-SoVITS报错分析__2a09b4681d]]
