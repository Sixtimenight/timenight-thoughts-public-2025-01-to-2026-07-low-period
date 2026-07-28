---
title: "python-docx 合并单元格访问 runs 时易触发 IndexError"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/格式不对，你对照一下，表就不对了 1 generated file__3740bed254.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/格式不对，你对照一下，表就不对了 1 generated file__3740bed254|格式不对，你对照一下，表就不对了 1 generated file__3740bed254]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - python-docx
  - bug-pattern
  - needs-verification
---

# python-docx 合并单元格访问 runs 时易触发 IndexError

在操作合并单元格时，若合并后目标单元格的段落中无 runs（如被清空或尚未添加文本），直接访问 runs[0] 会抛出 IndexError。稳健做法是先检查段落是否包含 runs，或使用 cell.text 赋值后再操作。

- 依据：Transcript 中首次脚本在第 100 行 set_font(cell.paragraphs[0].runs[0], ...) 处报 IndexError，Gemini 承认是合并单元格索引分配不当导致
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/格式不对，你对照一下，表就不对了 1 generated file__3740bed254|格式不对，你对照一下，表就不对了 1 generated file__3740bed254]]
