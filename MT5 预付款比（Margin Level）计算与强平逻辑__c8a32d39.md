---
title: "MT5 预付款比（Margin Level）计算与强平逻辑"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/BLK 流动性分析__a7cfe1076d.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/BLK 流动性分析__a7cfe1076d|BLK 流动性分析__a7cfe1076d]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - mt5
  - margin
  - risk-management
---

# MT5 预付款比（Margin Level）计算与强平逻辑

预付款比 = 净值 / 已用保证金 × 100%。低于 100% 会被强平，200% 仅是安全线边缘。强平线由经纪商设定（如 40%），预付款比与强平线之间的差距决定了你还能承受多少浮亏。高杠杆下，一次大幅波动就可能吃掉大量安全余量。

- 依据：对话中 ChatGPT 解释预付款比公式、强平线 40% 的含义及安全余量计算
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/BLK 流动性分析__a7cfe1076d|BLK 流动性分析__a7cfe1076d]]
