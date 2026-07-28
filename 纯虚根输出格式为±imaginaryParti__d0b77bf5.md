---
title: "纯虚根输出格式为±imaginaryParti"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/一元二次方程求解__14a9d6a24a.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/一元二次方程求解__14a9d6a24a|一元二次方程求解__14a9d6a24a]]"
source_range: "lines 1-210"
tags:
  - ai-chat
  - programming
  - c-language
  - complex-numbers
---

# 纯虚根输出格式为±imaginaryParti

当判别式Δ<0且b=0时，方程的根为纯虚数，实部为0。此时输出格式应为"%.2fi"和"-%.2fi"，不输出实部，仅保留虚部数值加i。

- 依据：ChatGPT 6专门针对纯虚根情况修改了代码，当b==0时输出"%.2fi"和"-%.2fi"格式。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/一元二次方程求解__14a9d6a24a|一元二次方程求解__14a9d6a24a]]
