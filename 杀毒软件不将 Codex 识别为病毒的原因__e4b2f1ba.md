---
title: "杀毒软件不将 Codex 识别为病毒的原因"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Codex 安全性问题__28d4d003ed.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Codex 安全性问题__28d4d003ed|Codex 安全性问题__28d4d003ed]]"
source_range: "lines 1-246"
tags:
  - ai-chat
  - security
  - antivirus
  - needs-verification
---

# 杀毒软件不将 Codex 识别为病毒的原因

Codex 被识别为用户主动运行的开发工具/AI agent，而非偷偷驻留、窃密、持久化、横向移动的恶意程序。其来源可信（官方签名）、行为上下文清晰（用户主动调用、在工作目录活动）、无典型木马特征（不静默驻留、不注入进程、不窃取浏览器数据），因此一般不会被 AV 当木马处理。

- 依据：ChatGPT 4 的回答从文件签名、恶意特征、行为上下文三个维度解释了杀毒软件的判断逻辑，并对比了 VS Code 插件、npm、pip 等类似工具。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Codex 安全性问题__28d4d003ed|Codex 安全性问题__28d4d003ed]]
