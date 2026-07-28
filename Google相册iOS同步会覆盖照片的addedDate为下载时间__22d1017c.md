---
title: "Google相册iOS同步会覆盖照片的addedDate为下载时间"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Google相册同步导致iOS时间戳混乱__e765e0d8-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Google相册同步导致iOS时间戳混乱__e765e0d8-b|Google相册同步导致iOS时间戳混乱__e765e0d8-b]]"
source_range: "lines 1-62"
tags:
  - ai-chat
  - google-photos
  - ios-sync
  - timestamp
---

# Google相册iOS同步会覆盖照片的addedDate为下载时间

Google相册在iOS上同步照片时，将照片添加到iOS照片库的时间戳设为下载时间，而非保留原始拍摄时间。这导致iOS照片库内addedDate与EXIF中的拍摄时间不一致，是第三方应用排序混乱的直接原因。

- 依据：Claude明确指出Google相册写入的是下载时间作为addedDate，而非原始拍摄时间
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Google相册同步导致iOS时间戳混乱__e765e0d8-b|Google相册同步导致iOS时间戳混乱__e765e0d8-b]]
