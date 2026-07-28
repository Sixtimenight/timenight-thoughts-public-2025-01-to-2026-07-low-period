---
title: "Windows 下可通过注册表写入用户变量使环境变量永久生效"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/临时的？怎么改成永久的__60b8eb10e7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/临时的？怎么改成永久的__60b8eb10e7|临时的？怎么改成永久的__60b8eb10e7]]"
source_range: "lines 1-67"
tags:
  - ai-chat
  - windows
  - environment-variables
---

# Windows 下可通过注册表写入用户变量使环境变量永久生效

在 PowerShell 中使用 [Environment]::SetEnvironmentVariable 命令并指定 User 参数，或者通过系统设置中的“编辑帐户的环境变量”手动添加，均可将变量写入当前用户注册表，实现永久生效。

- 依据：Gemini 回答中提供了 PowerShell 命令和图形界面两种方法，均指向修改用户环境变量以实现永久生效。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/临时的？怎么改成永久的__60b8eb10e7|临时的？怎么改成永久的__60b8eb10e7]]
