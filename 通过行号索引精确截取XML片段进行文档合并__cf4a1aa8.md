---
title: "通过行号索引精确截取XML片段进行文档合并"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1|Word复制整页内容到其他文件__eac75d39-1]]"
source_range: "lines 301-550"
tags:
  - ai-chat
  - docx-merge
  - python
  - xml-manipulation
  - needs-verification
---

# 通过行号索引精确截取XML片段进行文档合并

将两个document.xml按行读入列表，用切片操作拼接：封面行1(xml声明)+封面行2-1649(body到节2结束)+氢气行770-末尾(正文到</w:document>)，实现前两页替换。需用0-indexed和1-indexed小心换算。

- 依据：Transcript中用cover_lines[1:1649]取封面body到节2结束，用hydro_lines[769:]取氢气正文到结尾，拼接后写入氢气document.xml。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1|Word复制整页内容到其他文件__eac75d39-1]]
