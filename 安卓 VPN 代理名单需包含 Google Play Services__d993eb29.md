---
title: "安卓 VPN 代理名单需包含 Google Play Services"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/我怀疑是VPN的问题__b6bd2d07b9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/我怀疑是VPN的问题__b6bd2d07b9|我怀疑是VPN的问题__b6bd2d07b9]]"
source_range: "lines 1-62"
tags:
  - ai-chat
  - android
  - vpn
  - google-play-services
---

# 安卓 VPN 代理名单需包含 Google Play Services

在安卓手机上使用 VPN 时，若 Google Photos 备份失败，需确保代理名单中同时勾选 Google Photos、Google Play Services 和 Google 服务框架。因为 Google Photos 的后台上传任务由系统底层的 Play 服务执行，若 Play 服务未走 VPN，照片无法上传。

- 依据：Gemini 指出 Google Photos 的后台上传任务通常交给 Play 服务执行，若 Play 服务没连上 VPN，照片就传不上去
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/我怀疑是VPN的问题__b6bd2d07b9|我怀疑是VPN的问题__b6bd2d07b9]]
