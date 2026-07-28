---
title: "PowerShell 执行策略限制导致 profile.ps1 无法加载"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/这是为什么__ff1f2828-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/这是为什么__ff1f2828-9|这是为什么__ff1f2828-9]]"
source_range: "lines 1-215"
tags:
  - ai-chat
  - powershell
  - execution-policy
  - troubleshooting
---

# PowerShell 执行策略限制导致 profile.ps1 无法加载

系统默认 `Restricted` 策略会阻止 `.ps1` 脚本运行，包括 PowerShell 启动时自动加载的 `profile.ps1`。解决方法是以管理员身份运行 PowerShell 并执行 `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`，确认后重启 PowerShell 即可。`RemoteSigned` 策略允许本地脚本运行，仅要求网络下载的脚本有数字签名，是推荐的平衡方案。

- 依据：Claude 2 的回复解释了 Restricted 策略的限制及 Set-ExecutionPolicy RemoteSigned 的解决方法
- 来源：[[10-思考/AI对话归档/10-对话/Claude/这是为什么__ff1f2828-9|这是为什么__ff1f2828-9]]
