---
title: "Java版生成玩家搭建型铁傀儡的指令"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/Minecraft_ 玩家搭建铁傀儡教程__1468b745-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/Minecraft_ 玩家搭建铁傀儡教程__1468b745-0|Minecraft_ 玩家搭建铁傀儡教程__1468b745-0]]"
source_range: "lines 1-289"
tags:
  - ai-chat
  - minecraft
  - commands
  - java-edition
---

# Java版生成玩家搭建型铁傀儡的指令

在Java版中使用 `/summon minecraft:iron_golem ~ ~ ~ {PlayerCreated:1b}` 可生成一个玩家搭建型的友好铁傀儡。`{PlayerCreated:1b}` 是关键NBT标签，使其被视为玩家创造，永远不会攻击玩家。建议使用 `~ ~1 ~` 让它生成在头顶一格避免卡住。

- 依据：Grok 4 和 Grok 6 均提供了该指令及 PlayerCreated NBT 标签的说明
- 来源：[[10-思考/AI对话归档/10-对话/Grok/Minecraft_ 玩家搭建铁傀儡教程__1468b745-0|Minecraft_ 玩家搭建铁傀儡教程__1468b745-0]]
