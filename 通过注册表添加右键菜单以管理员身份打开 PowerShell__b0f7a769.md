---
title: "通过注册表添加右键菜单以管理员身份打开 PowerShell"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/右键的不是管理员状态__2e2f77589e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/右键的不是管理员状态__2e2f77589e|右键的不是管理员状态__2e2f77589e]]"
source_range: "lines 1-81"
tags:
  - ai-chat
  - windows
  - registry
  - right-click
  - needs-verification
---

# 通过注册表添加右键菜单以管理员身份打开 PowerShell

修改注册表 HKEY_CLASSES_ROOT\Directory\Background\shell，新建 PowerShellAdmin 项并配置其 command 子项指向启动命令。此方法可一劳永逸地在右键菜单中添加管理员模式打开 PowerShell 的选项，但操作注册表前建议备份。

- 依据：对话片段
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/右键的不是管理员状态__2e2f77589e|右键的不是管理员状态__2e2f77589e]]
