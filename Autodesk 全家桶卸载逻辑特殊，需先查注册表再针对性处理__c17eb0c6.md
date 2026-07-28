---
title: "Autodesk 全家桶卸载逻辑特殊，需先查注册表再针对性处理"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 1201-1500"
tags:
  - ai-chat
  - autodesk
  - powershell
  - uninstall
  - msiexec
---

# Autodesk 全家桶卸载逻辑特殊，需先查注册表再针对性处理

Autodesk 系列（AutoCAD、ACA、TeighaX 等）的卸载命令多样——有的走 `MsiExec.exe /X{GUID}`，有的走自有卸载管理器，有的需要语言包单独处理。不能简单地一条条跑，应先查询注册表中所有 Autodesk 相关项的 `DisplayName` 和 `UninstallString`，再根据具体路径编写卸载命令。

- 依据：Claude 34 提示 Autodesk 卸载逻辑特殊，有自己的卸载程序管理器，需先查注册表输出再编写准确命令
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
