---
title: "大字号+line-height:1 会导致文字被容器裁切"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - css-debugging
  - typography
  - needs-verification
---

# 大字号+line-height:1 会导致文字被容器裁切

在名片背面设计中，`Sixtimenight` 使用 44px 字号配合 `line-height: 1`，导致名字下半部分被卡片容器裁掉。这是一个典型的 CSS 排版陷阱：大字号时即使没有显式溢出，浏览器的行盒计算仍可能超出容器边界。修复方向：降低字号、增加 line-height、或为容器添加 `overflow: visible` / `padding-bottom`。

- 依据：用户 25 反馈「字体下半边被切的问题」，Claude 26 确认是 44px 字号 + line-height:1 导致
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Web3嘉年华名片设计指南__f7470f1e-0|Web3嘉年华名片设计指南__f7470f1e-0]]
