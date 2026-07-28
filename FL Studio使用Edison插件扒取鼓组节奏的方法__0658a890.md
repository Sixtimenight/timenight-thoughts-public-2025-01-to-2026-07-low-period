---
title: "FL Studio使用Edison插件扒取鼓组节奏的方法"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a|FL Studio默认BPM为130原因解析__b32237b1-a]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - fl-studio
  - needs-verification
---

# FL Studio使用Edison插件扒取鼓组节奏的方法

将音频拖入Edison后，使用Tools → Detect beats检测瞬态标记鼓点。调整阈值确保鼓点准确识别，随后通过Tools → Send to piano roll as → Drum score将切片自动转为MIDI音符导出至钢琴卷帘。

- 依据：DeepSeek12在用户11提问扒谱时，详细描述了Edison切片检测鼓点的方法。
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a|FL Studio默认BPM为130原因解析__b32237b1-a]]
