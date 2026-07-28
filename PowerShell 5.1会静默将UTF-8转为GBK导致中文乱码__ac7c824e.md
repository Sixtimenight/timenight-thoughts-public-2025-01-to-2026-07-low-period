---
title: "PowerShell 5.1会静默将UTF-8转为GBK导致中文乱码"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex能否读取IMA知识库内容__414723b7-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex能否读取IMA知识库内容__414723b7-f|Codex能否读取IMA知识库内容__414723b7-f]]"
source_range: "lines 1-293"
tags:
  - ai-chat
  - windows
  - encoding
  - needs-verification
---

# PowerShell 5.1会静默将UTF-8转为GBK导致中文乱码

在Windows环境下使用PowerShell 5.1时，Invoke-RestMethod会静默将请求Body从UTF-8编码转换为系统ANSI编码（中文Windows为GBK），即使显式设置Content-Type: charset=utf-8也无效，导致中文乱码且无任何错误提示。这会影响所有IMA API调用（notes、knowledge-base等模块）。解决方案包括：使用Python脚本检测并转换编码，或在PowerShell中使用[System.Text.Encoding]::Default读取后再以UTF-8写入。

- 依据：Claude在对话中明确指出此问题，ima skills文档中也包含UTF-8编码强制要求章节
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex能否读取IMA知识库内容__414723b7-f|Codex能否读取IMA知识库内容__414723b7-f]]
