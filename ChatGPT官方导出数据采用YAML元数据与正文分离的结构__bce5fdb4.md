---
title: "ChatGPT官方导出数据采用YAML元数据与正文分离的结构"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/生成图片请求__aec14a9911.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/生成图片请求__aec14a9911|生成图片请求__aec14a9911]]"
source_range: "lines 1-21"
tags:
  - ai-chat
  - data-format
---

# ChatGPT官方导出数据采用YAML元数据与正文分离的结构

ChatGPT官方导出的对话归档文件使用YAML格式的前缀存储元数据，包含平台标识、时间戳、会话ID及标签等字段，而实际的对话内容则作为正文跟在元数据之后。这种结构化的归档方式便于数据的长期存储、检索与二次处理。

- 依据：片段包含YAML头部（source_file, platform, created等）和message正文
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/生成图片请求__aec14a9911|生成图片请求__aec14a9911]]
