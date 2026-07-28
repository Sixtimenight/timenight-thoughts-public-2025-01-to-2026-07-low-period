---
title: "npm 未识别时先安装 Node.js LTS"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Twitter批量关注的PowerShell方案__09a16c6f-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Twitter批量关注的PowerShell方案__09a16c6f-9|Twitter批量关注的PowerShell方案__09a16c6f-9]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - troubleshooting
  - nodejs
  - powershell
---

# npm 未识别时先安装 Node.js LTS

当 PowerShell 报 `npm` 无法识别时，说明 Node.js 未安装。需前往 nodejs.org 下载 LTS 版本（左侧绿按钮），安装时一路 Next。安装后必须关闭并重新打开 PowerShell，否则环境变量不生效。验证命令：`node -v` 和 `npm -v` 都输出版本号即成功。

- 依据：用户5报npm不可用，Claude6建议安装Node.js LTS并重开PowerShell
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Twitter批量关注的PowerShell方案__09a16c6f-9|Twitter批量关注的PowerShell方案__09a16c6f-9]]
