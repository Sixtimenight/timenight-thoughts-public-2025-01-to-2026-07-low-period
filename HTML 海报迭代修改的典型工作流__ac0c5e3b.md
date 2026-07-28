---
title: "HTML 海报迭代修改的典型工作流"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OKX香港嘉年华邀请海报设计__65b2fb65-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OKX香港嘉年华邀请海报设计__65b2fb65-1|OKX香港嘉年华邀请海报设计__65b2fb65-1]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - ai-tools
  - workflow
  - html
---

# HTML 海报迭代修改的典型工作流

海报迭代通过 str_replace（修改已有文件）和 create_file（新建版本）两种工具调用完成。每次修改后使用 present_files 展示结果文件供用户确认。文件名按版本号递增（v2→v3→a4），事件名等文本通过 str_replace 精确替换。

- 依据：transcript 中展示了 str_replace 替换 Twitter handle、str_replace 替换活动名称、create_file 创建新版本海报、present_files 展示文件的一系列操作。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OKX香港嘉年华邀请海报设计__65b2fb65-1|OKX香港嘉年华邀请海报设计__65b2fb65-1]]
