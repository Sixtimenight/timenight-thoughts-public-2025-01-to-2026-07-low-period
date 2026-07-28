---
title: "TUN 模式可缓解加载失败但可能导致页面卡住"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/他 这 个 卡 了 很 长 时 间 , 大 概 率 是 这 个 加 载 失 败 了 , 还 是 失 败 的 。 [Audio included.](772fbe__bd15eabf7c.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/他 这 个 卡 了 很 长 时 间 , 大 概 率 是 这 个 加 载 失 败 了 , 还 是 失 败 的 。 [Audio included.](772fbe__bd15eabf7c|他 这 个 卡 了 很 长 时 间 , 大 概 率 是 这 个 加 载 失 败 了 , 还 是 失 败 的 。 [Audio included.](772fbe__bd15eabf7c]]"
source_range: "lines 1-31"
tags:
  - ai-chat
  - networking
  - troubleshooting
  - needs-verification
---

# TUN 模式可缓解加载失败但可能导致页面卡住

当网络请求因连接问题失败时，启用代理或隧道模式（如 TUN）可能让请求以更慢但可连接的方式继续，表现为页面长时间加载而非直接报错。这说明该模式有效，但速度或稳定性可能不足。

- 依据：Gemini 指出页面卡住但比直接报错有进步，说明 TUN 模式有效
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/他 这 个 卡 了 很 长 时 间 , 大 概 率 是 这 个 加 载 失 败 了 , 还 是 失 败 的 。 [Audio included.](772fbe__bd15eabf7c|他 这 个 卡 了 很 长 时 间 , 大 概 率 是 这 个 加 载 失 败 了 , 还 是 失 败 的 。 [Audio included.](772fbe__bd15eabf7c]]
