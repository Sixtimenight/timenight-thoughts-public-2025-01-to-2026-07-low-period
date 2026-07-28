---
title: "第三方应用照片排序混乱的根因是creationDate与addedDate不一致"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Google相册同步导致iOS时间戳混乱__e765e0d8-b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Google相册同步导致iOS时间戳混乱__e765e0d8-b|Google相册同步导致iOS时间戳混乱__e765e0d8-b]]"
source_range: "lines 1-62"
tags:
  - ai-chat
  - ios-photos
  - third-party-apps
  - root-cause
---

# 第三方应用照片排序混乱的根因是creationDate与addedDate不一致

部分第三方APP使用creationDate（对应拍摄时间，显示正常），部分使用addedDate或按导入顺序排列，导致照片在第三方应用中显示乱序。根本原因是Google相册同步时未正确将EXIF中的原始拍摄时间映射为iOS的creationDate。

- 依据：Claude指出第三方APP对PHAsset的时间戳字段使用不一致，Google相册写入下载时间而非原始拍摄时间
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Google相册同步导致iOS时间戳混乱__e765e0d8-b|Google相册同步导致iOS时间戳混乱__e765e0d8-b]]
