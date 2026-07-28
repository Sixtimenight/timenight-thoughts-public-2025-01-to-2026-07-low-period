---
title: "直接操作Word XML进行内容替换是脆弱的，应优先使用python-docx等库"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1|Word复制整页内容到其他文件__eac75d39-1]]"
source_range: "lines 301-550"
tags:
  - ai-chat
  - best-practice
  - docx-manipulation
  - needs-verification
---

# 直接操作Word XML进行内容替换是脆弱的，应优先使用python-docx等库

Transcript中通过bash_tool逐行读取、切片、替换rId、复制资源文件来合并.docx内容，涉及大量手动XML行号计算和rId冲突处理。正确做法应使用python-docx等库操作文档对象，避免破坏XML结构。

- 依据：Transcript全程用bash_tool和python3手动解析XML行号、处理rels文件、复制资源并重映射rId，过程繁琐且易出错。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1|Word复制整页内容到其他文件__eac75d39-1]]
