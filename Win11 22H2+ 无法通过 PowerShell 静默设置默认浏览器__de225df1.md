---
title: "Win11 22H2+ 无法通过 PowerShell 静默设置默认浏览器"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Win11默认浏览器从Chrome改为Edge__c5527031-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Win11默认浏览器从Chrome改为Edge__c5527031-7|将Win11默认浏览器从Chrome改为Edge__c5527031-7]]"
source_range: "lines 1-70"
tags:
  - ai-chat
  - needs-verification
---

# Win11 22H2+ 无法通过 PowerShell 静默设置默认浏览器

Windows 11（22H2 及以后版本）故意封锁了通过注册表直接写入默认浏览器的途径，不存在纯命令行绕过的方案。任何声称可以静默修改的脚本或工具在新版 Win11 上均无效，必须通过设置界面手动点击确认。

- 依据：Claude 在对话中明确指出 Win11 22H2 之后微软彻底锁死了注册表绕过方案，第三方工具（如 SetDefaultBrowser）在新版本也基本失效。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Win11默认浏览器从Chrome改为Edge__c5527031-7|将Win11默认浏览器从Chrome改为Edge__c5527031-7]]
