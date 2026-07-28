---
title: "REAPER 侧链压缩实现 Pumping 效果"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a|FL Studio默认BPM为130原因解析__b32237b1-a]]"
source_range: "lines 1951-2250"
tags:
  - ai-chat
  - sidechain
  - REAPER
  - mixing-technique
---

# REAPER 侧链压缩实现 Pumping 效果

将 Kick 轨道路由到 Bass 轨道的侧链输入（右键 Kick 轨道 → Route to track → 选择 Bass 轨道并勾选 Audio 1/2 → 3/4），在 Bass 轨道加载 ReaComp 并选择 Aux 3/4 为侧链输入，调节 Attack/Release 和阈值即可实现 FL Studio Peak Controller 类似效果。

- 依据：untrusted_transcript 中侧链压缩操作步骤
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/FL Studio默认BPM为130原因解析__b32237b1-a|FL Studio默认BPM为130原因解析__b32237b1-a]]
