---
title: "开启TUN模式可强制接管底层网卡防止代理泄漏"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/现在photos还是卡住__55c8de1a44.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/现在photos还是卡住__55c8de1a44|现在photos还是卡住__55c8de1a44]]"
source_range: "lines 1-66"
tags:
  - ai-chat
  - networking
---

# 开启TUN模式可强制接管底层网卡防止代理泄漏

系统底层服务（如上传）可能绕过普通代理设置导致连接失败。开启Clash的TUN模式或自动路由后，代理工具会接管底层网卡，强制所有流量（包括系统服务）走代理，从而堵住代理泄漏的死角。

- 依据：Gemini建议安卓用户开启Clash的TUN模式以确保Google上传服务无法绕开VPN
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/现在photos还是卡住__55c8de1a44|现在photos还是卡住__55c8de1a44]]
