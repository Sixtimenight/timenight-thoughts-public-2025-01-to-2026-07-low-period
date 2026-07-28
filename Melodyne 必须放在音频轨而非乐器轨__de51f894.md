---
title: "Melodyne 必须放在音频轨而非乐器轨"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/FL的melody插件介绍__40128ee126.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/FL的melody插件介绍__40128ee126|FL的melody插件介绍__40128ee126]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - fl-studio
  - melodyne
  - audio-routing
---

# Melodyne 必须放在音频轨而非乐器轨

Melodyne 是音频处理器，不是音源插件。把它插到乐器/MIDI 轨道会导致该轨道声音被截断或覆盖。正确做法是：把音频路由到独立的 Mixer 通道，再在该通道加载 Melodyne。

- 依据：ChatGPT 6 指出 Melodyne 插到乐器轨道会覆盖声音，建议放在独立音轨。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/FL的melody插件介绍__40128ee126|FL的melody插件介绍__40128ee126]]
