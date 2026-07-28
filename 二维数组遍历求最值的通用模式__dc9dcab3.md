---
title: "二维数组遍历求最值的通用模式"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/最大最小值寻找__34573736c0.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/最大最小值寻找__34573736c0|最大最小值寻找__34573736c0]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - algorithm
  - c-language
  - array
---

# 二维数组遍历求最值的通用模式

初始化最大值和最小值为数组第一个元素，然后双重循环遍历所有元素，逐个比较并更新。适用于任意大小的二维整数数组。

- 依据：ChatGPT 4 和 ChatGPT 6 的代码中均使用 max_value = min_value = a[0][0] 初始化，再通过双重 for 循环比较更新。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/最大最小值寻找__34573736c0|最大最小值寻找__34573736c0]]
