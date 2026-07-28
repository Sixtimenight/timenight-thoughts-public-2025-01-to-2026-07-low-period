---
title: "GCC 编译 C 文件前需确认文件编码为 UTF-8 或 ASCII"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2|hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2]]"
source_range: "lines 1-290"
tags:
  - ai-chat
  - gcc
  - encoding
  - c-compilation
  - troubleshooting
---

# GCC 编译 C 文件前需确认文件编码为 UTF-8 或 ASCII

GCC 是老派编译器，默认仅识别 UTF-8 或纯 ASCII 编码。若源文件含 BOM 或 null 字节（如从 Windows PowerShell `>` 重定向产生的 UTF-16 LE 文件），编译器会报 `stray` 错误和 `unknown type name` 等连锁错误。修复后即可正常编译。

- 依据：Gemini 指出 GCC 只能读懂 UTF-8 或 ASCII，UTF-16 LE 的占位符导致编译器崩溃
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2|hello.c_1_1_ error_ stray '_377' in program 1 _ _ff__fe_#_U+0000_i_U+0000_n___c5dc0970b2]]
