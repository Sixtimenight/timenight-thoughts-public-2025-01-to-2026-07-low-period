---
title: "死亡卡死 Bug 的通用修复手段"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/死亡瞬间bug分析__68d7376c36.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/死亡瞬间bug分析__68d7376c36|死亡瞬间bug分析__68d7376c36]]"
source_range: "lines 1-184"
tags:
  - ai-chat
  - minecraft
  - server-admin
  - needs-verification
---

# 死亡卡死 Bug 的通用修复手段

当年常用的修复手段包括：1) 连续执行 /kill 两次后再用 /spawn 或 /tp 强制复活；2) 删除服务端 world/playerdata/ 下对应 UUID 的 .dat 文件后重新进服；3) 更新或移除与死亡/复活/背包保护相关的插件；4) 将 Spigot 替换为 Paper 或 Purpur 等更稳定的核心以修复旧 Bug。

- 依据：ChatGPT 2 中列出了 /kill、/tp、/gamemode、/heal 等命令及删除玩家数据文件等修复方法。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/死亡瞬间bug分析__68d7376c36|死亡瞬间bug分析__68d7376c36]]
