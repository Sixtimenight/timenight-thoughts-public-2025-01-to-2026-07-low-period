---
title: "Winget export/import 可批量迁移可托管应用"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/联想电脑Windows11缺失功能__9278c925-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/联想电脑Windows11缺失功能__9278c925-2|联想电脑Windows11缺失功能__9278c925-2]]"
source_range: "lines 601-753"
tags:
  - ai-chat
  - winget
  - app-migration
  - windows
---

# Winget export/import 可批量迁移可托管应用

使用 `winget export -o applist.json` 导出当前已安装应用列表，新系统安装后通过 `winget import -i applist.json` 自动重新安装。但此方法不保留应用数据和设置，仅适用于通过winget托管的应用。

- 依据：Claude在方法二中提供了winget导出导入的命令行方案，作为全新安装时保留应用列表的替代方案。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/联想电脑Windows11缺失功能__9278c925-2|联想电脑Windows11缺失功能__9278c925-2]]
