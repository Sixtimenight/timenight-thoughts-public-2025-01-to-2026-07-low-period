---
title: "PowerShell SendKeys 模拟操作可切换默认浏览器"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/Windows 11_ Change Default Browser to Edge__773aac99-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/Windows 11_ Change Default Browser to Edge__773aac99-b|Windows 11_ Change Default Browser to Edge__773aac99-b]]"
source_range: "lines 1-129"
tags:
  - ai-chat
  - powershell
  - automation
  - needs-verification
---

# PowerShell SendKeys 模拟操作可切换默认浏览器

以管理员身份运行 PowerShell，通过 `Start-Process` 打开默认应用设置页，再用 `wscript.shell` 的 `SendKeys` 模拟输入 Edge 并回车选中。TAB 次数需根据界面微调（2~5次），该方法依赖 GUI 自动化，兼容性可能因系统版本或语言而异。

- 依据：Grok 2 提供了使用 SendKeys 模拟键盘操作的 PowerShell 代码
- 来源：[[10-思考/AI对话归档/10-对话/Grok/Windows 11_ Change Default Browser to Edge__773aac99-b|Windows 11_ Change Default Browser to Edge__773aac99-b]]
