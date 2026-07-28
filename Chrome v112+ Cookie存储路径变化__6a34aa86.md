---
title: "Chrome v112+ Cookie存储路径变化"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - chrome
  - cookies
  - file-location
---

# Chrome v112+ Cookie存储路径变化

Chrome 112及以上版本中，Cookie不再存储在Default\Cookies，而是存储在Default\Network\Cookies。如果按旧路径找不到Cookie文件，需要到Network子目录下查找。

- 依据：对话中提到"Chrome v112+ cookies are stored in Default\Network\Cookies rather than Default\Cookies directly"
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]
