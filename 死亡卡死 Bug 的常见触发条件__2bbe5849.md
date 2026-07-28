---
title: "死亡卡死 Bug 的常见触发条件"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/死亡瞬间bug分析__68d7376c36.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/死亡瞬间bug分析__68d7376c36|死亡瞬间bug分析__68d7376c36]]"
source_range: "lines 1-184"
tags:
  - ai-chat
  - minecraft
  - bug-causes
  - needs-verification
---

# 死亡卡死 Bug 的常见触发条件

该 Bug 多在以下时机触发：1) 玩家在受到致命伤害的同一 tick 内被传送或切换世界（如插件执行 /tp、/warp、/home）；2) 某些监听 onDeath 或 onRespawn 的插件（EssentialsXProtect、RPGItems、MyPet 等）拦截事件但未返回正确的 true/false 值；3) 服务端与客户端版本不匹配（尤其是 Forge + Bukkit 混合端或使用 ViaVersion）；4) 客户端高延迟叠加服务端 TPS 掉帧导致死亡包未正常同步。

- 依据：ChatGPT 4 和 ChatGPT 2 中分别分析了触发机制和常见原因。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/死亡瞬间bug分析__68d7376c36|死亡瞬间bug分析__68d7376c36]]
