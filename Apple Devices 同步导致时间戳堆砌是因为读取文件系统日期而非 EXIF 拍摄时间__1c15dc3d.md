---
title: "Apple Devices 同步导致时间戳堆砌是因为读取文件系统日期而非 EXIF 拍摄时间"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/谷歌相册备份保留原始时间戳__3df12c7d-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/谷歌相册备份保留原始时间戳__3df12c7d-6|谷歌相册备份保留原始时间戳__3df12c7d-6]]"
source_range: "lines 1201-1275"
tags:
  - ai-chat
---

# Apple Devices 同步导致时间戳堆砌是因为读取文件系统日期而非 EXIF 拍摄时间

Apple Devices 在同步时优先采用电脑文件系统的修改或创建日期，而非照片的 EXIF 原始拍摄时间。这导致手动复制到电脑的照片在 iPhone 上按复制日期排序，造成时间线挤在一起。相比之下，iCloud 和 Google Photos 会优先读取 EXIF 原拍摄时间。

- 依据：Apple Devices 同步不是优先读 EXIF 拍摄时间，而是容易用文件系统的修改/创建日期
- 来源：[[10-思考/AI对话归档/10-对话/Grok/谷歌相册备份保留原始时间戳__3df12c7d-6|谷歌相册备份保留原始时间戳__3df12c7d-6]]
