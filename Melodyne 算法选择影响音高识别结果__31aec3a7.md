---
title: "Melodyne 算法选择影响音高识别结果"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/调音无法识别原因__0b7b8da813.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/调音无法识别原因__0b7b8da813|调音无法识别原因__0b7b8da813]]"
source_range: "lines 1-150"
tags:
  - ai-chat
  - audio-editing
  - melodyne
  - algorithm-selection
---

# Melodyne 算法选择影响音高识别结果

Melodyne 根据素材自动选择分析算法：Melodic（旋律）、Percussive（打击乐）、Polyphonic（和弦）、Universal。误选 Percussive 或 Universal 会导致素材显示为竖线。解决办法是手动将算法切换为 Melodic 重新分析。

- 依据：ChatGPT 2 指出：算法选错会导致只能看到竖线，改成 Melodic 模式可重新分析。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/调音无法识别原因__0b7b8da813|调音无法识别原因__0b7b8da813]]
