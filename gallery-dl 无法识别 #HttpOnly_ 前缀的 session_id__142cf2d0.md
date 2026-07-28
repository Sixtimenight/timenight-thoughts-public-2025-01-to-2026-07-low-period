---
title: "gallery-dl 无法识别 #HttpOnly_ 前缀的 session_id"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]"
source_range: "lines 301-496"
tags:
  - ai-chat
  - gallery-dl
  - cookies
  - patreon
  - troubleshooting
---

# gallery-dl 无法识别 #HttpOnly_ 前缀的 session_id

Netscape 格式的 cookie 文件中，`#HttpOnly_` 前缀会导致 gallery-dl 无法识别该 cookie。需手动删除前缀，保留 `www.patreon.com` 等标准字段格式。

- 依据：用户导出 cookies.txt 后运行 gallery-dl 报 no session_id，Claude 发现 session_id 行以 #HttpOnly_www.patreon.com 开头，删除前缀后问题解决。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]
