---
title: "Chrome v112 之后 Cookie 存储位置从 Default 根目录移至 Network 子目录"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]"
source_range: "lines 301-546"
tags:
  - ai-chat
  - chrome
  - cookies
  - file-location
  - version-change
---

# Chrome v112 之后 Cookie 存储位置从 Default 根目录移至 Network 子目录

Chrome 112 版本起，Cookie 不再以独立文件形式存放在 `Default/` 目录下，而是移到了 `Default/Network/Cookies`。如果在该路径下找不到 Cookies 文件，应检查是否使用了 Guest 模式或未登录 Profile，可通过 `chrome://version/` 查看实际个人资料路径来确认。

- 依据：Claude 指出 Chrome v112 后 Cookie 存储在 Network 文件夹中，并建议用 chrome://version/ 确认 Profile 路径。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]
