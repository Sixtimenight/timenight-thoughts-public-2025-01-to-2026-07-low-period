---
title: "通过 PowerShell 打开 Edge 默认浏览器设置页"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Win11默认浏览器从Chrome改为Edge__c5527031-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Win11默认浏览器从Chrome改为Edge__c5527031-7|将Win11默认浏览器从Chrome改为Edge__c5527031-7]]"
source_range: "lines 1-70"
tags:
  - ai-chat
  - powershell
  - needs-verification
---

# 通过 PowerShell 打开 Edge 默认浏览器设置页

使用 `Start-Process "microsoft-edge://settings/defaultBrowser"` 可直接跳转到 Edge 内置的默认浏览器设置页面，打开后手动点击「设为默认值」按钮即可完成切换。

- 依据：Claude 提供的推荐方法之一，命令为 `Start-Process "microsoft-edge://settings/defaultBrowser"`。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Win11默认浏览器从Chrome改为Edge__c5527031-7|将Win11默认浏览器从Chrome改为Edge__c5527031-7]]
