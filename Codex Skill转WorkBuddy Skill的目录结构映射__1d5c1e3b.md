---
title: "Codex Skill转WorkBuddy Skill的目录结构映射"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Codex与WorkBuddy技能区别__a0484a7220.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Codex与WorkBuddy技能区别__a0484a7220|Codex与WorkBuddy技能区别__a0484a7220]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - codex
  - workbuddy
  - skill-conversion
---

# Codex Skill转WorkBuddy Skill的目录结构映射

.agents/skills/my-skill/ 对应 .codebuddy/skills/my-skill/（项目级）或 ~/.codebuddy/skills/my-skill/（用户级）。需删除Codex专属的agents/openai.yaml文件，将default_prompt内容合并进SKILL.md正文。MCP依赖不能直接复制frontmatter，需先在WorkBuddy中单独配置MCP再在SKILL.md中说明使用。

- 依据：对话中ChatGPT给出完整目录结构对比和转换规则，包括agents/openai.yaml的处理方式和MCP依赖的迁移方法。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Codex与WorkBuddy技能区别__a0484a7220|Codex与WorkBuddy技能区别__a0484a7220]]
