---
title: "Edison 插件用于音频切片与节拍检测"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a|FL Studio默认BPM为130原因解析__b32237b1-a]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - fl-studio
  - audio-editing
  - edison
  - 扒谱
---

# Edison 插件用于音频切片与节拍检测

在 FL Studio 中，Edison 是内置音频编辑工具，可通过混音器轨道加载（右键音频片段 → Assign to new mixer track → 选择 Edison），或从浏览器拖拽到通道机架。其核心功能包括瞬态检测（Ctrl+B 自动标记节奏点）、手动切片（Alt+C 切割），以及将切片导出为鼓组或旋律 MIDI 到钢琴卷帘。适用于扒谱中的节奏切片与环境音采样。

- 依据：对话中 DeepSeek 节点 29 详细说明了 Edison 的打开方式与切片功能，包括 Detect beats、Send to piano roll 等操作。
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a|FL Studio默认BPM为130原因解析__b32237b1-a]]
