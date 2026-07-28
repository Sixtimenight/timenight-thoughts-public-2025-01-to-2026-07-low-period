---
title: "不用GCD时可用迭代因子搜索实现分数约分"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed|生成下三角乘法表__8a0669caed]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - c-language
  - fraction-simplification
  - iterative-search
---

# 不用GCD时可用迭代因子搜索实现分数约分

若不使用GCD算法，可从分子分母中较小值开始递减遍历，找到第一个同时整除两者的因子即为最大约简因子，用该因子约分即可。代码在搜索到因子后需 break 退出循环。

- 依据：untrusted_transcript 中 ChatGPT 28 给出的非GCD约分思路（代码被截断）
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/生成下三角乘法表__8a0669caed|生成下三角乘法表__8a0669caed]]
