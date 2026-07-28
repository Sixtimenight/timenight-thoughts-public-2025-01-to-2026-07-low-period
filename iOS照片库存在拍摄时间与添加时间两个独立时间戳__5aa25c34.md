---
title: "iOS照片库存在拍摄时间与添加时间两个独立时间戳"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Google相册同步导致iOS时间戳混乱__e765e0d8-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Google相册同步导致iOS时间戳混乱__e765e0d8-b|Google相册同步导致iOS时间戳混乱__e765e0d8-b]]"
source_range: "lines 1-62"
tags:
  - ai-chat
  - ios-photos
  - metadata
  - google-photos-sync
---

# iOS照片库存在拍摄时间与添加时间两个独立时间戳

iOS系统为每张照片维护两个时间戳：拍摄时间（来自EXIF的creationDate）和添加到图库时间（addedDate）。Google相册同步时写入的addedDate是下载时间而非原始拍摄时间，导致第三方应用按addedDate排序时照片顺序混乱。

- 依据：Claude解释iOS维护两个时间戳，Google相册写入下载时间作为addedDate，第三方APP调用PHAsset时行为不同
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Google相册同步导致iOS时间戳混乱__e765e0d8-b|Google相册同步导致iOS时间戳混乱__e765e0d8-b]]
