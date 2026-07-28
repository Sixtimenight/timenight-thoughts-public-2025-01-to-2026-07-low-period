---
title: "砖块搬运问题的穷举约束求解框架"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/C语言数列求和__cd609818e3.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/C语言数列求和__cd609818e3|C语言数列求和__cd609818e3]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - algorithm
  - enumeration
  - competitive-programming
---

# 砖块搬运问题的穷举约束求解框架

通过两层循环穷举男人和女人的人数，根据总人数 N 计算出小孩人数，再验证砖块总数是否等于 N 且小孩人数为偶数。核心约束为：men*3 + women*2 + children/2 == N 且 children%2 == 0。无解时输出 "No solution!"。

- 依据：对话中用户提出古典算术搬砖问题，ChatGPT 给出两层循环穷举男人和女人、计算小孩并验证约束的 C 语言实现
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/C语言数列求和__cd609818e3|C语言数列求和__cd609818e3]]
