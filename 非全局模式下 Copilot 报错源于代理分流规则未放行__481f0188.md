---
title: "非全局模式下 Copilot 报错源于代理分流规则未放行"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/全局就能打开了。这该咋办__b0ca4aceee.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/全局就能打开了。这该咋办__b0ca4aceee|全局就能打开了。这该咋办__b0ca4aceee]]"
source_range: "lines 1-75"
tags:
  - ai-chat
  - proxy
---

# 非全局模式下 Copilot 报错源于代理分流规则未放行

当未开启全局代理时，代理工具未识别 Copilot 流量需走代理，导致请求被拦截或直连国内服务器触发报错。解决核心在于修改代理工具的分流规则，将相关域名指向代理出口。

- 依据：用户提问全局模式下的 Copilot 报错问题，Gemini 指出问题出在分流规则
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/全局就能打开了。这该咋办__b0ca4aceee|全局就能打开了。这该咋办__b0ca4aceee]]
