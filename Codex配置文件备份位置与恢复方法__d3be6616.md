---
title: "Codex配置文件备份位置与恢复方法"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016|主对话完整版-32-消息31017-32016]]"
source_range: "lines 4201-4500"
tags:
  - ai-chat
  - tech
  - codex
  - config-management
---

# Codex配置文件备份位置与恢复方法

Codex修改配置前会在同目录自动生成`config.toml.bak`备份，不会存到`backups/`项目代码目录。Windows路径为`%USERPROFILE%\.codex\`，macOS/Linux为`~/.codex/`。恢复方法：复制bak文件覆盖损坏的config.toml，完全关闭Codex后重启即可。若bak也损坏，可删除config.toml和auth.json让程序自动生成出厂默认配置，但会清空所有自定义设置。

- 依据：untrusted_transcript中关于Codex备份逻辑、bak文件位置、恢复命令及故障排查的内容
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016|主对话完整版-32-消息31017-32016]]
