---
title: "将外部内容接入 Codex 的可行绕路方式"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex能否读取IMA知识库内容__081492a8-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex能否读取IMA知识库内容__081492a8-7|Codex能否读取IMA知识库内容__081492a8-7]]"
source_range: "lines 1-93"
tags:
  - ai-chat
  - codex
  - workaround
---

# 将外部内容接入 Codex 的可行绕路方式

如果第三方应用不支持直接 API 接入，可行的替代路径包括：手动导出内容（复制文本、导出 Markdown/文档）后喂给 Codex；将导出的文件放入 Codex 可访问的工作目录；如果内容是公开网页订阅源，可直接提供原始 URL 让 Codex 抓取。

- 依据：Claude 在消息 019f44b3-d401 中列出三种绕路方式
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex能否读取IMA知识库内容__081492a8-7|Codex能否读取IMA知识库内容__081492a8-7]]
