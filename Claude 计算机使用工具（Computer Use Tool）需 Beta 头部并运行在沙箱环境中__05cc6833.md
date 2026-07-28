---
title: "Claude 计算机使用工具（Computer Use Tool）需 Beta 头部并运行在沙箱环境中"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/电脑版app可用性__082624f8-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/电脑版app可用性__082624f8-b|电脑版app可用性__082624f8-b]]"
source_range: "lines 76-309"
tags:
  - ai-chat
  - computer-use-tool
  - api
  - beta
---

# Claude 计算机使用工具（Computer Use Tool）需 Beta 头部并运行在沙箱环境中

该 API 功能允许 Claude 通过截图和鼠标/键盘控制进行自主桌面交互，需要在请求中包含 Beta 头部（如 computer-use-2025-11-24）。运行环境为沙箱化的 Linux 虚拟机，包含虚拟显示器、窗口管理器和预装应用。支持 Zero Data Retention（ZDR）安排。

- 依据：Claude API Docs 中 computer-use-tool 页面
- 来源：[[10-思考/AI对话归档/10-对话/Claude/电脑版app可用性__082624f8-b|电脑版app可用性__082624f8-b]]
