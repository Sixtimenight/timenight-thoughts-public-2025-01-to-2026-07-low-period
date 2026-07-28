---
title: "iOS 批量导入照片卡死问题与分批方案"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]"
source_range: "lines 901-1200"
tags:
  - ai-chat
  - ios-performance
  - batch-processing
  - troubleshooting
---

# iOS 批量导入照片卡死问题与分批方案

iOS 处理大量图片写入相册库时存在性能瓶颈，5000 张一次性导入会导致界面冻结在点击共享的瞬间。解决方案是分批操作：每次选 100-200 张，分几十批导入，期间保持屏幕不锁、不切 App。如果已卡死，强制退出文件 App 重新分批即可。

- 依据：Claude 58 指出 5000 张一次性太多导致卡死，建议分批 100-200 张重新操作
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
