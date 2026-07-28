---
title: "使用 Merge 覆写规则将目标域名强制前置到代理"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/Clash verge怎么办__bc604c26ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/Clash verge怎么办__bc604c26ef|Clash verge怎么办__bc604c26ef]]"
source_range: "lines 1-70"
tags:
  - ai-chat
  - needs-verification
---

# 使用 Merge 覆写规则将目标域名强制前置到代理

在 Clash Verge 中遇到特定域名无法走代理的问题时，可通过新建 Merge 配置，将相关域名规则置于代理分组之前。该方法通过修改配置优先级，使这些域名的流量强制导向代理节点，从而绕过直连限制。

- 依据：untrusted_transcript 描述了通过 Clash Verge 的 Merge 功能将 bing.com, microsoft.com, copilot 等域名插队到代理规则前的配置方法
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/Clash verge怎么办__bc604c26ef|Clash verge怎么办__bc604c26ef]]
