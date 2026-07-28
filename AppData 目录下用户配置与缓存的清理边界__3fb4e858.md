---
title: "AppData 目录下用户配置与缓存的清理边界"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/C盘优化方法__f3ce8ea1-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/C盘优化方法__f3ce8ea1-8|C盘优化方法__f3ce8ea1-8]]"
source_range: "lines 1-153"
tags:
  - ai-chat
  - data-management
---

# AppData 目录下用户配置与缓存的清理边界

AppData 目录内的清理需区分缓存与配置：Local\Temp 和 CrashDumps 通常可直接删除；浏览器缓存（Chrome/Edge User Data\Default\Cache）可清理以释放空间；而 Roaming 和 Local 下的软件配置目录乱删会导致设置丢失，需谨慎操作。

- 依据：Users 目录及 AppData\Local 里常见可删的表格
- 来源：[[10-思考/AI对话归档/10-对话/Claude/C盘优化方法__f3ce8ea1-8|C盘优化方法__f3ce8ea1-8]]
