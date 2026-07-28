---
title: "预付款比（Margin Level）的定义与爆仓逻辑"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/黄金79手价值计算__96e1a4be3c.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/黄金79手价值计算__96e1a4be3c|黄金79手价值计算__96e1a4be3c]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - trading
  - margin
  - risk-management
  - needs-verification
---

# 预付款比（Margin Level）的定义与爆仓逻辑

预付款比 = 净值 ÷ 已用保证金 × 100%。净值 = 余额 + 浮动盈亏；已用保证金 = 当前所有仓位占用保证金总额。TMGM 常见爆仓线约 50%，低于该值系统强制平仓。预付款比越高，账户抗波动能力越强；100% 以下进入危险区，50% 以下触发强平。

- 依据：ChatGPT 6 中给出预付款比公式、净值与已用保证金的定义，以及 TMGM 爆仓线约 50% 的说明。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/黄金79手价值计算__96e1a4be3c|黄金79手价值计算__96e1a4be3c]]
