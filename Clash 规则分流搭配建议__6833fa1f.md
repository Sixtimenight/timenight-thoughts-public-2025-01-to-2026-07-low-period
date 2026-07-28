---
title: "Clash 规则分流搭配建议"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/有没有机场推荐下的？我以前用的魔戒.com，跟我的服务器混着来__3fd17d274b.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/有没有机场推荐下的？我以前用的魔戒.com，跟我的服务器混着来__3fd17d274b|有没有机场推荐下的？我以前用的魔戒.com，跟我的服务器混着来__3fd17d274b]]"
source_range: "lines 1-70"
tags:
  - ai-chat
  - networking
  - needs-verification
---

# Clash 规则分流搭配建议

AI 服务固定走 RackNerd 服务器以保持原生 IP 稳定防风控。流媒体走机场的香港或新加坡节点利用专线带宽。常规上网设置自动选延迟最低节点。

- 依据：untrusted_transcript 中 Gemini 给出的 Clash 规则分流方案
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/有没有机场推荐下的？我以前用的魔戒.com，跟我的服务器混着来__3fd17d274b|有没有机场推荐下的？我以前用的魔戒.com，跟我的服务器混着来__3fd17d274b]]
