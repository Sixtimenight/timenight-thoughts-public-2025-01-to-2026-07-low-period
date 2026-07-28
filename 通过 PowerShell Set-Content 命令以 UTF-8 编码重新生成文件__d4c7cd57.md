---
title: "通过 PowerShell Set-Content 命令以 UTF-8 编码重新生成文件"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2|hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2]]"
source_range: "lines 1-290"
tags:
  - ai-chat
  - powershell
  - utf-8
  - file-encoding
  - cli
---

# 通过 PowerShell Set-Content 命令以 UTF-8 编码重新生成文件

使用 `Set-Content -Path hello.c -Value '...' -Encoding UTF8` 可以强制 PowerShell 以 UTF-8 编码写入文件，覆盖原有的 UTF-16 LE 编码。这是比 `>` 重定向更可靠的方式，因为 `>` 不支持指定编码参数。

- 依据：Gemini 提供的方案 B 中使用了 `Set-Content -Path hello.c -Value ... -Encoding UTF8` 命令
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2|hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2]]
