---
title: "Cities: Skylines 2 掉帧根因是市民模型缺少 LOD，而非牙齿本身"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/Cities_ Skylines 2 Teeth LOD Optimization__16dbbb7e-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/Cities_ Skylines 2 Teeth LOD Optimization__16dbbb7e-e|Cities_ Skylines 2 Teeth LOD Optimization__16dbbb7e-e]]"
source_range: "lines 1-214"
tags:
  - ai-chat
  - game-optimization
  - lod
  - cities-skylines-2
---

# Cities: Skylines 2 掉帧根因是市民模型缺少 LOD，而非牙齿本身

游戏发售初期被玩家发现市民模型连单颗牙齿都独立建模（单个嘴巴/牙齿模型超 6000 顶点），且无论远近都渲染最高细节，缺少 LOD 切换。当城市人口达到数千上万时，GPU 被大量无用高多边形数据拖垮，导致严重掉帧。牙齿只是导火索，根子是市民模型整体没有做好远近细节切换。Colossal Order 承认问题并承诺后续补丁优化。

- 依据：Grok 2 对 CS2 牙齿卡顿梗的技术分析，指出 NPC 模型缺少 LOD 是核心问题，牙齿只是典型代表
- 来源：[[10-思考/AI对话归档/10-对话/Grok/Cities_ Skylines 2 Teeth LOD Optimization__16dbbb7e-e|Cities_ Skylines 2 Teeth LOD Optimization__16dbbb7e-e]]
