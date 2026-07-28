---
title: "用venv隔离Python项目依赖"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]"
source_range: "lines 1351-1650"
tags:
  - ai-chat
  - python
  - venv
  - best-practice
---

# 用venv隔离Python项目依赖

使用python3 -m venv创建虚拟环境来安装项目依赖，避免污染系统级Python环境，是推荐的最佳实践。

- 依据：Claude 80建议用venv来装pytelegrambotapi和google-generativeai依赖
- 来源：[[10-思考/AI对话归档/10-对话/Claude/OpenClaw 安装和任务完成指南__39729bc1-f|OpenClaw 安装和任务完成指南__39729bc1-f]]
