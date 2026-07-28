---
title: "config.toml 中只有改错 model_provider 会真正影响使用"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - codex
  - config
---

# config.toml 中只有改错 model_provider 会真正影响使用

config.toml 里真正有风险的操作只有一种：把顶部 `model_provider` 改成一个不存在的 provider 名称，会导致 App 找不到配置而报错连不上模型。其余设置（model、reasoning_effort、plugins、mcp_servers、desktop 等）改动都是可逆的偏好调整，不会导致 App 崩溃。

- 依据：Claude 16 分析了各配置项的重要程度
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
