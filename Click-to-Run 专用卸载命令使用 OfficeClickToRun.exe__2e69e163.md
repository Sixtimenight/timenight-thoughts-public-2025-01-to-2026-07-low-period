---
title: "Click-to-Run 专用卸载命令使用 OfficeClickToRun.exe"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - office
  - troubleshooting
---

# Click-to-Run 专用卸载命令使用 OfficeClickToRun.exe

Click-to-Run 方式的 Office 卸载需使用专用命令：`OfficeClickToRun.exe scenario=install scenariosubtype=ARP sourcetype=None productstoremove=<ProductID>`。产品 ID 可通过查询注册表 `HKLM:\SOFTWARE\Microsoft\Office\ClickToRun\Configuration` 下的 `ProductReleaseIds` 获取。

- 依据：对话中 Claude 提供了 Click-to-Run 卸载命令模板，并指导用户查询 ProductReleaseIds
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]
