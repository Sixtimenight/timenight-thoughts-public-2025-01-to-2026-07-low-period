---
title: "docx 文件验证与修复流程"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/生成符合格式的文件__599a55c3-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/生成符合格式的文件__599a55c3-f|生成符合格式的文件__599a55c3-f]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - docx
  - validation
  - xml
---

# docx 文件验证与修复流程

创建或编辑 docx 文件后应进行验证。验证失败时，需用 unpack.py 解压 XML，手动修复后使用 pack.py 重新打包。pack.py 的 --validate false 参数可跳过验证步骤。auto-repair 能修复 durableId 超限和缺失 xml:space 属性，但无法修复结构性的 XML 错误（如元素嵌套错误、缺少关系文件等）。

- 依据：SKILL.md 中 Validation、Editing Existing Documents 三步骤及 auto-repair 能力与限制说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/生成符合格式的文件__599a55c3-f|生成符合格式的文件__599a55c3-f]]
