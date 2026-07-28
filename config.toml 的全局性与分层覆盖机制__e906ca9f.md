---
title: "config.toml 的全局性与分层覆盖机制"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 1501-1800"
tags:
  - ai-chat
  - codex
  - config
  - global-config
---

# config.toml 的全局性与分层覆盖机制

config.toml 放在 ~/.codex/config.toml，是全局配置文件，Codex 桌面版、CLI、VS Code 扩展共用。它支持三层覆盖：全局配置 → 项目级配置（项目目录下 .codex/config.toml）→ CLI 临时覆盖（-c key=value）。

- 依据：Claude 32 在对话中解释了 config.toml 的全局性和分层覆盖机制
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
