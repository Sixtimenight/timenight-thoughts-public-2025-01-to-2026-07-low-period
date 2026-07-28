---
title: "NewTone 插件用于音高分析与旋律提取"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a|FL Studio默认BPM为130原因解析__b32237b1-a]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - fl-studio
  - pitch-analysis
  - newtone
  - 扒谱
---

# NewTone 插件用于音高分析与旋律提取

NewTone 是 FL Studio 内置的音高修正与旋律分析插件，需将 WAV 文件拖入通道机架后右键替换为 NewTone。点击 Analyze 按钮可显示音高曲线，调整 Sensitivity 过滤噪音后，拖动音符块手动修正，再通过 Tools → Convert to score and dump to piano roll 导出 MIDI 到钢琴卷帘。适用于人声或乐器旋律扒谱与和弦分析。

- 依据：对话中 DeepSeek 节点 29 详细说明了 NewTone 的加载步骤、Analyze 功能与导出到钢琴卷帘的方法。
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a|FL Studio默认BPM为130原因解析__b32237b1-a]]
