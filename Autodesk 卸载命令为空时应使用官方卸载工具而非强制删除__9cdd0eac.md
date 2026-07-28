---
title: "Autodesk 卸载命令为空时应使用官方卸载工具而非强制删除"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 1501-1675"
tags:
  - ai-chat
  - windows-software
  - uninstall
  - needs-verification
---

# Autodesk 卸载命令为空时应使用官方卸载工具而非强制删除

当注册表中 UninstallString 为空时（如 AutoCAD 本体、ACAD Private、Language Pack、ACA MEP），说明走的是 Autodesk 自己的安装管理器，不在注册表记录卸载命令。这类组件必须使用官方 Setup.exe 或控制面板程序和功能进行卸载，强行命令删除容易留下残留。

- 依据：Claude 36 指出 AutoCAD 本体等无 UninstallString 的 Autodesk 组件需用 Setup.exe 或控制面板卸载
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
