---
title: "拯救者集显模式下亮度无法调节的排查步骤"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-13-消息12007-13007.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-13-消息12007-13007|主对话完整版-13-消息12007-13007]]"
source_range: "lines 20735-20884"
tags:
  - ai-chat
  - hardware-troubleshooting
  - legion
  - brightness
---

# 拯救者集显模式下亮度无法调节的排查步骤

集显模式亮度由核显驱动、热键驱动、电源管理或BIOS控制。优先重装核显驱动+热键驱动（从联想官网装，别用驱动精灵），并关闭Windows自适应亮度。若无效，检查BIOS中Graphics Device设为混合模式、Backlight设为Enabled，最后用SFC/DISM修复系统。

- 依据：消息12760中豆包给出的拯救者集显模式亮度故障排查指南，按重启→驱动→电源→BIOS→系统修复的顺序排列。
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-13-消息12007-13007|主对话完整版-13-消息12007-13007]]
