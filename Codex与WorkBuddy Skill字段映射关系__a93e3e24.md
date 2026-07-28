---
title: "Codex与WorkBuddy Skill字段映射关系"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Codex与WorkBuddy技能区别__a0484a7220.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Codex与WorkBuddy技能区别__a0484a7220|Codex与WorkBuddy技能区别__a0484a7220]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - codex
  - workbuddy
  - field-mapping
---

# Codex与WorkBuddy Skill字段映射关系

Codex的policy.allow_implicit_invocation:false 对应WorkBuddy的disable-model-invocation:true。Codex的interface.display_name/short_description合并进WorkBuddy的name/description。WorkBuddy特有扩展字段包括allowed-tools、context:fork、agent、model、user-invocable、Skill hooks等，这些不是Codex Agent Skills基础规范的一部分。

- 依据：对话中ChatGPT详细列出字段转换规则，包括禁止自动调用的映射、界面字段的处理和WorkBuddy扩展字段说明。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Codex与WorkBuddy技能区别__a0484a7220|Codex与WorkBuddy技能区别__a0484a7220]]
