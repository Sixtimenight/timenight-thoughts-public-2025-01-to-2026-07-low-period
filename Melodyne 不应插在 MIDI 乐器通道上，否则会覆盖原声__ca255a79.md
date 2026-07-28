---
title: "Melodyne 不应插在 MIDI 乐器通道上，否则会覆盖原声"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/FL的melody插件介绍__40128ee126.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/FL的melody插件介绍__40128ee126|FL的melody插件介绍__40128ee126]]"
source_range: "lines 301-514"
tags:
  - ai-chat
  - melodyne
  - fl-studio
  - routing
---

# Melodyne 不应插在 MIDI 乐器通道上，否则会覆盖原声

把 Melodyne 插在原本承载 MIDI 乐器的 Mixer 通道会导致该通道只播放 Melodyne 捕获的音频，MIDI 乐器被"接管"。正确做法是把 Melodyne 放在独立的音频通道上，保持乐器通道走正常的 MIDI→音频链路。

- 依据：ChatGPT 18 指出 Melodyne 插在乐器通道会覆盖 MIDI 声音，修复方式是移走到独立音频通道并恢复乐器通道的路由。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/FL的melody插件介绍__40128ee126|FL的melody插件介绍__40128ee126]]
