---
title: "DeepSeek V4 Flash 思考模式导致输出中断的解决方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8|嘉年华后的懒惰和无力感__1d82ab99-8]]"
source_range: "lines 1201-1500"
tags:
  - ai-chat
  - deepseek
  - thinking-mode
  - troubleshooting
---

# DeepSeek V4 Flash 思考模式导致输出中断的解决方法

DeepSeek V4 Flash 默认开启 thinking 模式，可能导致输出到一半中断。在 config.yaml 的对应模型下添加 requestOptions.extraBodyFields.thinking: false 即可关闭。若仍有问题，可换用非思考版本或改用 deepseek-v4-pro（稳定性更好）。

- 依据：Claude 72 解释这是 DS V4 Flash 思考模式导致，建议在 config.yaml 加 thinking: false 参数，并推荐 Pro 版本作为替代。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/嘉年华后的懒惰和无力感__1d82ab99-8|嘉年华后的懒惰和无力感__1d82ab99-8]]
