---
title: "docx-js 文档创建必须显式设置页面尺寸"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/生成符合格式的文件__599a55c3-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/生成符合格式的文件__599a55c3-f|生成符合格式的文件__599a55c3-f]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - docx
  - docx-js
  - page-setup
---

# docx-js 文档创建必须显式设置页面尺寸

docx-js 默认使用 A4 纸张（11906×16838 DXA），而非 US Letter（12240×15840 DXA）。创建文档时必须通过 sections[].properties.page.size 显式指定宽高（以 DXA 为单位，1440 DXA = 1 英寸），否则在不同平台上渲染尺寸不一致。横向页面需传入纵向尺寸并设置 orientation: PageOrientation.LANDSCAPE，docx-js 内部会自动交换宽高。

- 依据：SKILL.md 中明确说明 docx-js defaults to A4, not US Letter，并给出 A4 和 US Letter 的 DXA 尺寸及横向页面处理方式
- 来源：[[10-思考/AI对话归档/10-对话/Claude/生成符合格式的文件__599a55c3-f|生成符合格式的文件__599a55c3-f]]
