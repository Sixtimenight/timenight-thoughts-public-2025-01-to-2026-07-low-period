---
title: "Skill迁移的通用分层编写策略"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Codex与WorkBuddy技能区别__a0484a7220.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Codex与WorkBuddy技能区别__a0484a7220|Codex与WorkBuddy技能区别__a0484a7220]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - skill-design
  - cross-platform
---

# Skill迁移的通用分层编写策略

编写Skill时最好分两层：第一层写通用的SKILL.md工作流程（纯说明型内容可在两平台直接复用）；第二层再分别添加Codex或WorkBuddy专属的工具权限、路径、MCP和子Agent配置。这样迁移成本最低。纯说明型技能如report-writer在两边基本都能使用，只需调整存放目录和少量元数据。

- 依据：对话中ChatGPT建议'分成两层'的编写策略，并举例说明纯说明型技能的可复用性。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Codex与WorkBuddy技能区别__a0484a7220|Codex与WorkBuddy技能区别__a0484a7220]]
