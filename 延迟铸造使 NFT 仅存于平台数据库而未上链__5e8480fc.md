---
title: "延迟铸造使 NFT 仅存于平台数据库而未上链"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/也没有__8086381396.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/也没有__8086381396|也没有__8086381396]]"
source_range: "lines 1-65"
tags:
  - ai-chat
  - nft
  - web3
---

# 延迟铸造使 NFT 仅存于平台数据库而未上链

NFT 在 OpenSea 显示但链上无记录，是因为使用了延迟铸造机制。此时数据仅存于平台服务器，未触发区块链写操作。只有当 NFT 被购买或转移时，才会消耗 Gas 并在链上生成铸造记录。

- 依据：Gemini 解释 OpenSea 显示 1 ITEM 但 PolygonScan 无匹配记录的原因是延迟铸造。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/也没有__8086381396|也没有__8086381396]]
