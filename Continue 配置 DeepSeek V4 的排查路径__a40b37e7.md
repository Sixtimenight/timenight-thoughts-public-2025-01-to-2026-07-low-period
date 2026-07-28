---
title: "Continue 配置 DeepSeek V4 的排查路径"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8|嘉年华后的懒惰和无力感__1d82ab99-8]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - continue
  - debugging
  - deepseek
---

# Continue 配置 DeepSeek V4 的排查路径

Continue 使用 openai provider 连接 DeepSeek 时，需将 apiBase 设为 https://api.deepseek.com/v1（注意末尾的 /v1），而非 https://api.deepseek.com。若 provider 设为 deepseek 后出现 "No chat model selected" 已知 bug，应改回 openai provider 并显式指定 apiBase。保存后需完全关闭并重启 Cursor，而非仅保存配置。

- 依据：untrusted_transcript 中用户 57-69 的对话记录了完整的排查过程与解决方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8|嘉年华后的懒惰和无力感__1d82ab99-8]]
