---
title: "mklink创建符号链接失败时的解决方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - windows
  - cmd
  - troubleshooting
---

# mklink创建符号链接失败时的解决方法

当执行mklink /D报错"当文件已存在时，无法创建该文件"时，说明robocopy的/MOVE参数未成功删除原目录。解决方法是手动用rmdir /S /Q删除原目录，然后再执行mklink命令。

- 依据：用户执行mklink时遇到"当文件已存在时，无法创建该文件"错误，Claude建议用rmdir /S /Q手动删除原目录后再重试
- 来源：[[10-思考/AI对话归档/10-对话/Claude/将Chrome数据迁移到Edge浏览器__89509703-a|将Chrome数据迁移到Edge浏览器__89509703-a]]
