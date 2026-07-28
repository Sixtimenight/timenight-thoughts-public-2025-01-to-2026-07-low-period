---
title: "Google Photos 按内容哈希去重，不会重复上传相同照片"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/谷歌相册备份保留原始时间戳__3df12c7d-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/谷歌相册备份保留原始时间戳__3df12c7d-6|谷歌相册备份保留原始时间戳__3df12c7d-6]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - google-photos
  - backup
  - deduplication
---

# Google Photos 按内容哈希去重，不会重复上传相同照片

Google Photos 备份时通过照片内容哈希值判断是否完全相同，而非按文件名或路径。如果手动复制的照片与云端已备份的完全一致（像素、EXIF 数据基本一致），Google Photos 会自动检测为已备份，只上传元数据确认，不重新上传完整文件，不占用额外存储空间，时间线上也只显示一份。极少数情况下（照片被旋转/裁剪/编辑、HEIC 转 JPG 有细微差异、旧备份低质量新备份高质量）可能短暂出现两张，可手动删除其中一张或直接忽略。

- 依据：Grok 对用户 18 关于谷歌相册备份保留原始时间戳的回复
- 来源：[[10-思考/AI对话归档/10-对话/Grok/谷歌相册备份保留原始时间戳__3df12c7d-6|谷歌相册备份保留原始时间戳__3df12c7d-6]]
