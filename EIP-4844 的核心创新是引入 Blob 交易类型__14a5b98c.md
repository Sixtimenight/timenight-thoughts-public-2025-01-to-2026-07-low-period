---
title: "EIP-4844 的核心创新是引入 Blob 交易类型"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7|EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7]]"
source_range: "lines 1-97"
tags:
  - ai-chat
  - ethereum
  - eip-4844
---

# EIP-4844 的核心创新是引入 Blob 交易类型

EIP-4844（Proto-Danksharding）于 2024 年 3 月 13 日随 Dencun 升级上线以太坊主网。其核心创新是引入交易类型 0x03（Blob-carrying transactions），每个 Blob 可携带约 125 KB 数据，每个区块目标包含 3 个 Blob（最多 6 个），通过独立的 Blob Gas 机制动态定价。Blob 数据不能被 EVM 执行访问，只能验证其 KZG 承诺，且仅在共识层临时保存约 4096 个 epoch（约 18 天）后自动删除。

- 依据：Grok 对 EIP-4844 的解释，包含 Blob 交易类型、125 KB 数据量、3/6 Blob 上限、KZG 承诺及 4096 epoch 临时存储等细节
- 来源：[[10-思考/AI对话归档/10-对话/Grok/EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7|EIP-4844：Proto-Danksharding 与 Blob 交易__3b072b27-7]]
