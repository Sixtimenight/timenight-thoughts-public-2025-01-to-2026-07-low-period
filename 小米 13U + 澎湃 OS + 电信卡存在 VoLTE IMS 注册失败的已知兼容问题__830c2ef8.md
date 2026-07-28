---
title: "小米 13U + 澎湃 OS + 电信卡存在 VoLTE/IMS 注册失败的已知兼容问题"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/网络连接故障排查__bd61501aad.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/网络连接故障排查__bd61501aad|网络连接故障排查__bd61501aad]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - device-specific
  - xiaomi
  - hyperos
  - needs-verification
---

# 小米 13U + 澎湃 OS + 电信卡存在 VoLTE/IMS 注册失败的已知兼容问题

小米 13 Ultra 切换到澎湃 OS 后，部分用户反馈出现电信卡无信号、仅限紧急呼叫的问题，典型表现为信号强度 2147 dBm、无法搜索到电信网络或 IMS 注册失败。这与电信 VoLTE/IMS 制式注册依赖有关，排查优先级：系统版本兼容性 → 网络模式（强制 4G）→ VoLTE 开关 → APN 重置 → 基带硬件检测。

- 依据：ChatGPT 6 和 8 均提到小米 13U + 澎湃 OS + 电信卡组合存在注册失败的用户反馈。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/网络连接故障排查__bd61501aad|网络连接故障排查__bd61501aad]]
