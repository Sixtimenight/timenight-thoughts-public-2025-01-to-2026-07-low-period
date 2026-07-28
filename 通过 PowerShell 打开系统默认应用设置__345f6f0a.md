---
title: "通过 PowerShell 打开系统默认应用设置"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Win11默认浏览器从Chrome改为Edge__c5527031-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Win11默认浏览器从Chrome改为Edge__c5527031-7|将Win11默认浏览器从Chrome改为Edge__c5527031-7]]"
source_range: "lines 1-70"
tags:
  - ai-chat
  - powershell
  - needs-verification
---

# 通过 PowerShell 打开系统默认应用设置

使用 `Start-Process "ms-settings:defaultapps"` 可打开 Windows 系统默认应用设置页面，在搜索框输入 edge 后点击 Microsoft Edge → 设为默认，完成浏览器切换。

- 依据：Claude 提供的备选方法，命令为 `Start-Process "ms-settings:defaultapps"`。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Win11默认浏览器从Chrome改为Edge__c5527031-7|将Win11默认浏览器从Chrome改为Edge__c5527031-7]]
