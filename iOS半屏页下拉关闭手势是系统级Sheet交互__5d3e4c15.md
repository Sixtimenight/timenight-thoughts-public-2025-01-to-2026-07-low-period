---
title: "iOS半屏页下拉关闭手势是系统级Sheet交互"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/iOS半屏页面下拉关闭手势__a56c4481-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/iOS半屏页面下拉关闭手势__a56c4481-a|iOS半屏页面下拉关闭手势__a56c4481-a]]"
source_range: "lines 1-113"
tags:
  - ai-chat
  - ios
  - gesture
  - sheet-modal
---

# iOS半屏页下拉关闭手势是系统级Sheet交互

iOS的半屏/卡片式模态页面（Sheet）支持下拉关闭手势（Swipe to Dismiss），从屏幕顶部偏下区域起始滑动会触发关闭而非页面内滚动。内容较少或手势起点靠近顶部拖动条时更容易误触发。

- 依据：Claude 2在对话中识别该功能为Sheet/Modal Presentation，并解释了误触发原因
- 来源：[[10-思考/AI对话归档/10-对话/Claude/iOS半屏页面下拉关闭手势__a56c4481-a|iOS半屏页面下拉关闭手势__a56c4481-a]]
