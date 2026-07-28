---
title: "gallery-dl 会覆盖 cookies 文件，需用独立 session 文件"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]"
source_range: "lines 301-496"
tags:
  - ai-chat
  - gallery-dl
  - cookies
  - workaround
---

# gallery-dl 会覆盖 cookies 文件，需用独立 session 文件

gallery-dl 运行时会刷新 cookies 文件，把临时 session cookie 写回，可能覆盖掉原始的 session_id。解决方案是新建仅包含 session_id 的独立文件（如 patreon_session.txt），运行命令时指向该文件。

- 依据：用户发现运行后 session_id 消失，Claude 解释是 gallery-dl 的 cookies 更新机制，建议用单独文件存放 session_id 避免被覆盖。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/下载Patreon作者作品的方法__b429d94f-e|下载Patreon作者作品的方法__b429d94f-e]]
