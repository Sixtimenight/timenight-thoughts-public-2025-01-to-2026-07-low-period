---
title: "手动设置 APN 可解决自动分配失败"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/有流量还是没网__f691905823.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/有流量还是没网__f691905823|有流量还是没网__f691905823]]"
source_range: "lines 1-71"
tags:
  - ai-chat
  - network-troubleshooting
---

# 手动设置 APN 可解决自动分配失败

内地基站可能无法自动给香港卡分配正确的接入点信息。建议手动新建 APN，名称填 csl，APN 填 mobile 或 csl，保存后切换飞行模式生效。

- 依据：untrusted_transcript 中 Gemini 建议手动设置 APN 为 mobile 或 csl
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/有流量还是没网__f691905823|有流量还是没网__f691905823]]
