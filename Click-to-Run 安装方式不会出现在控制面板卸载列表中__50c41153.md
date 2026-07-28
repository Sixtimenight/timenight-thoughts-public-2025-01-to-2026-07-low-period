---
title: "Click-to-Run 安装方式不会出现在控制面板卸载列表中"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - office
  - troubleshooting
---

# Click-to-Run 安装方式不会出现在控制面板卸载列表中

Office 的 Click-to-Run（即点即用）安装方式不走标准 MSI 协议，因此不会出现在控制面板「程序和功能」、`wmic product` 查询结果中。这是正常现象，不是幽灵软件。确认方式：任务管理器查看进程、文件关联、或检查 `C:\Program Files\Microsoft Office` 路径是否存在。

- 依据：对话中 Claude 确认用户 Office 为 Click-to-Run 方式，wmic 查不到主体条目但能看到 Click-to-Run 组件
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Word2021幽灵软件无法卸载__5c9f1d58-3|Word2021幽灵软件无法卸载__5c9f1d58-3]]
