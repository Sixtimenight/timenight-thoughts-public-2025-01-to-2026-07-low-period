---
title: "Fantia Fanclub API 支持分页获取所有 post ID"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - fantia
  - api
  - web-scraping
  - needs-verification
---

# Fantia Fanclub API 支持分页获取所有 post ID

Fantia 提供 REST API 接口 `https://fantia.jp/api/v1/fanclubs/{fanclub_id}/posts?page={page}&limit=30`，返回 JSON 数据中的 `fanclub_posts` 数组包含所有帖子 ID。通过循环翻页（每页 30 条，不足 30 条即为最后一页）可获取作者全部帖子 ID 列表，再逐个请求获取图片链接。

- 依据：对话中 Claude 提供的 Python 代码展示了通过该 API 分页获取 post_id 的逻辑。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量下载fantia作者作品的方法__4dd96a88-1|批量下载fantia作者作品的方法__4dd96a88-1]]
