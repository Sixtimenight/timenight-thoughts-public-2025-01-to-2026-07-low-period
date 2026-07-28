---
title: "docx 解包工具路径与命令格式"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1|Word复制整页内容到其他文件__eac75d39-1]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - docx
  - tool-reference
  - unpack
---

# docx 解包工具路径与命令格式

解包 .docx 文件的脚本位于 /mnt/skills/public/docx/scripts/office/unpack.py，命令格式为 `python /mnt/skills/public/docx/scripts/office/unpack.py [source.docx] [output_dir/]`。该工具会解压 XML、合并相邻 run、转换智能引号为 XML 实体。

- 依据：Claude 通过 find 命令确认 unpack.py 路径，并用其成功解包两个 .docx 文件
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1|Word复制整页内容到其他文件__eac75d39-1]]
