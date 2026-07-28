---
title: "EIP-4844 为 L2 Rollup 提供了廉价的数据可用性方案"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7|EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7]]"
source_range: "lines 1-97"
tags:
  - ai-chat
  - layer2
  - rollup
  - data-availability
---

# EIP-4844 为 L2 Rollup 提供了廉价的数据可用性方案

在 EIP-4844 之前，Layer 2 Rollup 需通过 Calldata 将交易数据永久发布到以太坊主网，成本高昂导致 L2 用户 Gas 费居高不下。EIP-4844 允许 Rollup 用 Blob 替代大部分 Calldata 来发布交易批次，大幅降低了数据发布成本，上线后许多 L2 的 Gas 费一度降至原来的几分之一。这种设计体现了以太坊「Rollup-Centric」路线：主网专注安全和数据可用性，执行交给 Layer 2。

- 依据：Grok 解释 EIP-4844 前后的 L2 数据发布方式对比及 Gas 费下降情况
- 来源：[[10-思考/AI对话归档/10-对话/Grok/EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7|EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7]]
