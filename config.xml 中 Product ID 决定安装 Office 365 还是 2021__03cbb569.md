---
title: "config.xml 中 Product ID 决定安装 Office 365 还是 2021"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - office
  - odt
  - config-xml
  - needs-verification
---

# config.xml 中 Product ID 决定安装 Office 365 还是 2021

使用 ODT 安装时，config.xml 中的 <Product ID> 节点决定安装哪个版本：O365ProPlusRetail 对应 Microsoft 365，HomeStudent2021Retail 对应 Office 2021 家庭和学生版。错误配置 Product ID 会导致装错版本。

- 依据：untrusted_transcript 中 config.xml 示例使用 O365ProPlusRetail 来安装 365 版本
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]
