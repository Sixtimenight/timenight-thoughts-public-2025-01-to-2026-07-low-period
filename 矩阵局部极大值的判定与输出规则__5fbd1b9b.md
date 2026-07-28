---
title: "矩阵局部极大值的判定与输出规则"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/计算矩阵元素和__2ede8fb0c5.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/计算矩阵元素和__2ede8fb0c5|计算矩阵元素和__2ede8fb0c5]]"
source_range: "lines 1-201"
tags:
  - ai-chat
  - algorithm
  - matrix
  - local-maximum
---

# 矩阵局部极大值的判定与输出规则

非边界元素 A[i][j] 若大于上下左右四个相邻元素，则为局部极大值。输出格式为“元素值 行号 列号”，行列从 1 开始，按行号递增、同行按列号递增排列；若无局部极大值则输出“None 总行数 总列数”。遍历范围为 i∈[1,M-2], j∈[1,N-2]。

- 依据：ChatGPT 6 提供的解法遍历非边界元素，比较四个邻居并按指定格式输出。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/计算矩阵元素和__2ede8fb0c5|计算矩阵元素和__2ede8fb0c5]]
