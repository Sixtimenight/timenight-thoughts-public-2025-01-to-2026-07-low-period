---
title: "Edge 浏览器 Cookies 文件被锁定导致 gallery-dl 无法读取"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - edge
  - cookies
  - permission
  - troubleshooting
---

# Edge 浏览器 Cookies 文件被锁定导致 gallery-dl 无法读取

Edge 运行时会在文件级别锁定 `Cookies` 数据库文件，导致 gallery-dl 通过 `--cookies-from-browser edge` 读取时报 Permission denied。解决方案是先关闭所有 Edge 窗口，释放文件锁后再执行下载命令。

- 依据：日志显示 `[Errno 13] Permission denied` 指向 Edge 的 Cookies 文件路径。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]
