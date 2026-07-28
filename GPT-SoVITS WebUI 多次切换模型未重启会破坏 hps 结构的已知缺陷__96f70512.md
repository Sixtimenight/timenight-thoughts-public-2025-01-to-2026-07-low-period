---
title: "GPT-SoVITS WebUI 多次切换模型未重启会破坏 hps 结构的已知缺陷"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/GPT-SoVITS报错分析__2a09b4681d.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/GPT-SoVITS报错分析__2a09b4681d|GPT-SoVITS报错分析__2a09b4681d]]"
source_range: "lines 1-150"
tags:
  - ai-chat
  - gpt-sovits
  - webui-bug
  - needs-verification
---

# GPT-SoVITS WebUI 多次切换模型未重启会破坏 hps 结构的已知缺陷

v2pro WebUI 存在一个已知行为缺陷：切换 G/S 模型后若未重启 WebUI，hps 会被 append 成 list 而非覆盖为新的 HParams 对象。这会导致后续推理时 `hps.data.sampling_rate` 报错。

- 依据：untrusted_transcript 中 ChatGPT 2 提到的第三种原因：一次性加载多个模型（WebUI BUG），hps 被 append 成 list
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/GPT-SoVITS报错分析__2a09b4681d|GPT-SoVITS报错分析__2a09b4681d]]
