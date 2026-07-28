---
title: "CC-Switch MSI 安装失败（错误 2755）的替代方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]"
source_range: "lines 2101-2205"
tags:
  - ai-chat
  - windows-install
  - fallback-strategy
---

# CC-Switch MSI 安装失败（错误 2755）的替代方案

当 CC-Switch 安装报错 2755 时，可尝试用管理员权限运行 `msiexec /i` 命令强制安装，或直接放弃该工具改用手动编辑配置文件。手动方案不依赖图形界面工具，能实现完全相同的路由切换效果，且更稳定。

- 依据：关于 msiexec 管理员安装和放弃 CC-Switch 转而手动配置的建议
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex接入第三方API配置__73c64c19-6|Codex接入第三方API配置__73c64c19-6]]
