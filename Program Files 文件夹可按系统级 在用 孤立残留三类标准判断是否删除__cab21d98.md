---
title: "Program Files 文件夹可按系统级/在用/孤立残留三类标准判断是否删除"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 1501-1675"
tags:
  - ai-chat
  - windows-software
  - cleanup
  - framework
---

# Program Files 文件夹可按系统级/在用/孤立残留三类标准判断是否删除

判断 Program Files 下某文件夹能否删除，可分为三类：系统级组件（Microsoft、dotnet、Common Files 等）绝对不动；正在使用的软件（创作工具、游戏、开发环境、VPN 等）保留；孤立残留（已卸载软件的遗留文件夹、无对应软件的目录）可安全删除。不确定的需先确认用途。

- 依据：Claude 38 和 Claude 42 均按此三类框架对 Program Files 和 Program Files (x86) 目录进行分类
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
