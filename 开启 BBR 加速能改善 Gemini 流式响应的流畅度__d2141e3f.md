---
title: "开启 BBR 加速能改善 Gemini 流式响应的流畅度"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/不过跑Gemini不用天天屏蔽是真的__d64ad6ee8a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/不过跑Gemini不用天天屏蔽是真的__d64ad6ee8a|不过跑Gemini不用天天屏蔽是真的__d64ad6ee8a]]"
source_range: "lines 1-54"
tags:
  - ai-chat
  - networking
  - optimization
---

# 开启 BBR 加速能改善 Gemini 流式响应的流畅度

Gemini 的响应是流式的，BBR 能减少丢包带来的卡顿，使回答像打字机一样吐出，从而提升文字为主、视频为辅的 Gemini 使用体验。延迟并非第一优先级，稳定性才是。

- 依据：一定要开启 BBR 加速。Gemini 的响应是流式的，BBR 能减少丢包带来的卡顿，让回答像打字机一样吐出来时更加顺滑
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/不过跑Gemini不用天天屏蔽是真的__d64ad6ee8a|不过跑Gemini不用天天屏蔽是真的__d64ad6ee8a]]
