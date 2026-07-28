---
title: "VPN 全局模式 vs 分流模式对系统服务的影响"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/我怀疑是VPN的问题__b6bd2d07b9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/我怀疑是VPN的问题__b6bd2d07b9|我怀疑是VPN的问题__b6bd2d07b9]]"
source_range: "lines 1-62"
tags:
  - ai-chat
  - vpn
  - networking
  - global-mode
---

# VPN 全局模式 vs 分流模式对系统服务的影响

VPN 的分流/规则模式可能让部分流量绕过代理直连，被防火墙拦截。对于依赖多域名和系统底层服务的应用（如 Google Photos），切换为全局代理模式可强制所有流量走 VPN，避免因规则不完善导致的连通性问题。

- 依据：Gemini 解释分流模式下部分上传流量会绕过 VPN 直连被防火墙拦截，建议切换为全局代理模式
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/我怀疑是VPN的问题__b6bd2d07b9|我怀疑是VPN的问题__b6bd2d07b9]]
