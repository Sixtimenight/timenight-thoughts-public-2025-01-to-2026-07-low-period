---
title: "通过注册表 ProductReleaseIds 识别 Office 具体版本"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - office
  - registry
  - diagnostics
  - needs-verification
---

# 通过注册表 ProductReleaseIds 识别 Office 具体版本

查询 HKLM:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration 下的 ProductReleaseIds 字段，可以精确识别已安装的 Office 版本（如 HomeStudent2021Retail、O365ProPlusRetail 等），这是后续执行正确卸载或安装命令的前提。

- 依据：用户运行 Get-ItemProperty 命令返回 ProductReleaseIds 为 OneNoteFreeRetail,HomeStudent2021Retail
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]
