---
title: "UWP 或自定义安装路径的软件在注册表中无记录，需用 winget 或应用自身卸载"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 1201-1500"
tags:
  - ai-chat
  - powershell
  - winget
  - uwp
  - uninstall
---

# UWP 或自定义安装路径的软件在注册表中无记录，需用 winget 或应用自身卸载

WeMod 和 NVIDIA Nsight Visual Studio Edition 在注册表的 Uninstall 键下完全无记录，说明它们走的是 UWP 或自定义安装路径。对这类软件应改用 `winget uninstall --name <name> --silent`，或到对应应用程序内卸载。

- 依据：Claude 26 指出 WeMod 和 Nsight 可能走 UWP 或自定义路径，Claude 28 给出 winget 替代方案
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
