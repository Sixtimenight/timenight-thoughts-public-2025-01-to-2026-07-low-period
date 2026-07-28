---
title: "Chainlink 通过多源多节点聚合取中位数来抵御数据造假"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/我就是想学一下他的技术而已。想了解一下他怎么解决预言机难题的。__a7a6898a4c.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/我就是想学一下他的技术而已。想了解一下他怎么解决预言机难题的。__a7a6898a4c|我就是想学一下他的技术而已。想了解一下他怎么解决预言机难题的。__a7a6898a4c]]"
source_range: "lines 1-84"
tags:
  - ai-chat
  - chainlink
  - oracle
  - data-aggregation
  - needs-verification
---

# Chainlink 通过多源多节点聚合取中位数来抵御数据造假

Chainlink 从 CoinMarketCap、币安、火币等多个数据源同时抓取，并由数十个独立节点分别去获取数据。聚合合约会剔除异常值（过高或过低的报错数据），取中位数作为最终结果。这样即使少数节点想造假，也无法影响最终输出。

- 依据：Gemini 2 描述了 Chainlink 的去中心化数据源与节点聚合机制
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/我就是想学一下他的技术而已。想了解一下他怎么解决预言机难题的。__a7a6898a4c|我就是想学一下他的技术而已。想了解一下他怎么解决预言机难题的。__a7a6898a4c]]
