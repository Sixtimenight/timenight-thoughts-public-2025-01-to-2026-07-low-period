---
title: "UTF-8 字节被 GBK/GB18030 误读会导致中文用户名乱码并吞掉反斜杠"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]"
source_range: "lines 301-488"
tags:
  - ai-chat
  - encoding
  - mojibake
  - windows
  - gbk
  - utf-8
---

# UTF-8 字节被 GBK/GB18030 误读会导致中文用户名乱码并吞掉反斜杠

当 Windows 系统用 GBK/CP936 解码 UTF-8 编码的中文用户名时，会产生乱码（如 六时夜 → 鍏椂澶淺）。更关键的是，UTF-8 的字节序列在 GB18030 4-byte 映射下可能把路径分隔符 `\` 的字节吸收进最后一个解码字符，导致配置文件中用户名后缺少反斜杠。这是编码层的不匹配，与 TOML 转义无关。

- 依据：untrusted_transcript 中 Claude 8 的思考过程分析了 GB18030 将 UTF-8 字节解码为 5 个字符的机制，并指出反斜杠字节被吸收进最后一个字符
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]
