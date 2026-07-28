---
title: "保留 Microsoft Visual C++ 和 .NET 运行时"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 601-900"
tags:
  - ai-chat
---

# 保留 Microsoft Visual C++ 和 .NET 运行时

Microsoft Visual C++ Redistributable 和 .NET Runtime/Host 是大量第三方软件的底层运行依赖。随意删除这些组件会导致依赖它们的应用程序出现运行错误或崩溃。

- 依据：文本中明确标记为“不要动”的类别，并说明“大量软件依赖，删了会报错”
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
