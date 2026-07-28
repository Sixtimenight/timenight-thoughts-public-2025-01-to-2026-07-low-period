---
title: "WorkBuddy无障碍控件暴露情况决定自动化方案"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]"
source_range: "lines 751-1050"
tags:
  - ai-chat
  - accessibility
  - ui-automation
  - needs-verification
---

# WorkBuddy无障碍控件暴露情况决定自动化方案

判断WorkBuddy能否用UI Automation非视觉化操作，需用Accessibility Insights for Windows或Inspect工具检查输入框和回答区域：若暴露Edit/ValuePattern则输入可完全非视觉化；若暴露Text/Document/TextPattern则回答可直接读取；若只能看到整体Pane则用复制按钮或剪贴板；控件树和复制都不可用时才用截图识别兜底。

- 依据：部分Electron或自绘界面可能只暴露部分控件……能看到ControlType.Edit、ValuePattern：输入可以完全非视觉化……只能看到一个整体Pane：尝试复制回答按钮或剪贴板方案……控件树和复制功能都不可用：才需要把截图识别作为兜底。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Loop engineering 解析__629457c0b8|Loop engineering 解析__629457c0b8]]
