---
title: "时间欺骗（Time Spoofing）是真实存在的攻击技术"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/病毒利用系统时间欺骗绕过杀毒软件__b49bb9a5-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/病毒利用系统时间欺骗绕过杀毒软件__b49bb9a5-a|病毒利用系统时间欺骗绕过杀毒软件__b49bb9a5-a]]"
source_range: "lines 1-82"
tags:
  - ai-chat
  - security
  - time-spoofing
---

# 时间欺骗（Time Spoofing）是真实存在的攻击技术

许多软件的许可证或证书校验依赖本地系统时钟而非可信外部时间源（如NTP服务器），攻击者通过篡改系统时间可绕过基于时间戳的校验逻辑，触发授权过期或证书失效。这类手法在恶意代码分析和渗透测试中有实际先例。

- 依据：Claude在对话中解释time spoofing是documented attack technique，依赖本地系统时钟而非NTP校时
- 来源：[[10-思考/AI对话归档/10-对话/Claude/病毒利用系统时间欺骗绕过杀毒软件__b49bb9a5-a|病毒利用系统时间欺骗绕过杀毒软件__b49bb9a5-a]]
