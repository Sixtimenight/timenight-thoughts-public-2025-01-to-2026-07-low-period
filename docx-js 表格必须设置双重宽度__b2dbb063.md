---
title: "docx-js 表格必须设置双重宽度"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/生成符合格式的文件__599a55c3-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/生成符合格式的文件__599a55c3-f|生成符合格式的文件__599a55c3-f]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - docx
  - docx-js
  - table-width
---

# docx-js 表格必须设置双重宽度

使用 docx-js 创建表格时，必须同时设置表格的 width（WidthType.DXA）和每个 TableCell 的 width，两者必须匹配。columnWidths 数组之和必须等于表格总宽度。省略任一宽度设置会导致某些平台（如 Google Docs）渲染错乱。表格宽度应使用 DXA 绝对值而非百分比。

- 依据：SKILL.md 中 CRITICAL 提示 Tables need dual widths，并给出 WidthType.DXA 的正确用法和常见错误示例
- 来源：[[10-思考/AI对话归档/10-对话/Claude/生成符合格式的文件__599a55c3-f|生成符合格式的文件__599a55c3-f]]
