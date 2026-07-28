---
title: "PowerShell 设置环境变量需使用 $env: 前缀"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/你看看这个输出是有效还是无效的__652d09b7fa.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/你看看这个输出是有效还是无效的__652d09b7fa|你看看这个输出是有效还是无效的__652d09b7fa]]"
source_range: "lines 1-58"
tags:
  - ai-chat
  - powershell
  - programming
---

# PowerShell 设置环境变量需使用 $env: 前缀

在 Windows PowerShell 中不能使用 Linux/macOS 的 `export` 命令来设置环境变量。正确的语法应使用 `$env:VARIABLE_NAME="value"` 的形式，且不需要用大括号 `{}` 包裹。若使用大括号，PowerShell 会将其识别为代码块（ScriptBlock），导致仅打印文本而不执行。

- 依据：Gemini 2 指出 export 是 Linux/macOS 专用命令，大括号会被识别为代码块。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/你看看这个输出是有效还是无效的__652d09b7fa|你看看这个输出是有效还是无效的__652d09b7fa]]
