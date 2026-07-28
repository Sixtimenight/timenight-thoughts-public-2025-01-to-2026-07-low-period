---
title: "Penalized 1 变体中 y_D² 对全局最小值的影响"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/多维测试函数Penalized 1分析__f29d477d-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/多维测试函数Penalized 1分析__f29d477d-2|多维测试函数Penalized 1分析__f29d477d-2]]"
source_range: "lines 1-264"
tags:
  - ai-chat
  - optimization-test-function
  - needs-verification
---

# Penalized 1 变体中 y_D² 对全局最小值的影响

标准 Penalized 1 函数末项为 (y_D−1)²，全局最小值为 0（所有 Xᵢ=−1）。当末项改为 y_D² 时，全局最小值变为 π/D（D=5 时约 0.6283），最小值点位置不变但最优值不再为零。

- 依据：untrusted_transcript 中指出代码实现 k2=y_end^2 而非 (y_end-1)^2，并分析了最小值变化
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/多维测试函数Penalized 1分析__f29d477d-2|多维测试函数Penalized 1分析__f29d477d-2]]
