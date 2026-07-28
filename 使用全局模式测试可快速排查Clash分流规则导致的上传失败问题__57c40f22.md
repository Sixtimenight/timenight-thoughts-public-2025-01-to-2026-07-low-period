---
title: "使用全局模式测试可快速排查Clash分流规则导致的上传失败问题"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/我的VPN是clash，怎么设置__3ee8fb18be.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/我的VPN是clash，怎么设置__3ee8fb18be|我的VPN是clash，怎么设置__3ee8fb18be]]"
source_range: "lines 1-82"
tags:
  - ai-chat
  - troubleshooting
---

# 使用全局模式测试可快速排查Clash分流规则导致的上传失败问题

当Clash的规则模式导致特定应用（如Google Photos）域名未被正确识别而直连被拦截时，强制切换至全局模式能让所有流量走代理。若全局模式下问题消失，则证实是规则未涵盖相关域名，需更新订阅或手动添加规则。

- 依据：Gemini建议将Clash模式从规则切换为全局以测试Google Photos上传是否恢复
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/我的VPN是clash，怎么设置__3ee8fb18be|我的VPN是clash，怎么设置__3ee8fb18be]]
