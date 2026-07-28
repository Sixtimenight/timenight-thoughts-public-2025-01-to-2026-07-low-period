---
title: "PowerShell 的 $env: 环境变量设置是临时的"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/你看看这个输出是有效还是无效的__652d09b7fa.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/你看看这个输出是有效还是无效的__652d09b7fa|你看看这个输出是有效还是无效的__652d09b7fa]]"
source_range: "lines 1-58"
tags:
  - ai-chat
  - powershell
  - system
---

# PowerShell 的 $env: 环境变量设置是临时的

通过 `$env:` 前缀在 PowerShell 中设置的环境变量仅在当前会话中有效。关闭当前 PowerShell 窗口后，这些配置会失效，下次打开需要重新运行设置命令。

- 依据：Gemini 2 提示这种 $env: 的设置方式是临时的，关掉窗口配置就失效。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/你看看这个输出是有效还是无效的__652d09b7fa|你看看这个输出是有效还是无效的__652d09b7fa]]
