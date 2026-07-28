---
title: "WizTree 扫完后界面卡顿的排查与解决"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/这是为什么__ff1f2828-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/这是为什么__ff1f2828-9|这是为什么__ff1f2828-9]]"
source_range: "lines 1-215"
tags:
  - ai-chat
  - wiztree
  - performance
  - ui-optimization
---

# WizTree 扫完后界面卡顿的排查与解决

WizTree 扫完后操作界面仍卡顿，通常是渲染问题。有效解决方法包括：按 F9 关闭 Treemap（彩色方块图）视图、取消勾选「显示动态值」减少实时刷新、设置最小文件大小过滤器减少显示条目、关闭 GPU 加速选项、关闭文件树实时高亮。若内存占用过高（扫完 C 盘可能占 300-500MB），也会加剧卡顿。

- 依据：Claude 8、10、12 逐步排查了 WizTree 卡顿原因，最终确认 Treemap 渲染是主要瓶颈，F9 可快速关闭
- 来源：[[10-思考/AI对话归档/10-对话/Claude/这是为什么__ff1f2828-9|这是为什么__ff1f2828-9]]
