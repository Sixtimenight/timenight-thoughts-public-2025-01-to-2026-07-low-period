---
title: "Get-Package 的 Name 字段是注册表名而非控制面板显示名"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - powershell
  - naming
  - registry
---

# Get-Package 的 Name 字段是注册表名而非控制面板显示名

`Get-Package` 列出的软件 Name 来自注册表，与控制面板中看到的显示名可能不同。确认卸载目标时应先导出列表或用 `Where-Object` 模糊搜索，从输出中复制准确的 Name 值填入卸载数组，不要凭猜测填写。

- 依据：Claude 解释 Get-Package 认的名字是注册表里的名，与控制面板显示名有差异，建议先导出列表对照
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
