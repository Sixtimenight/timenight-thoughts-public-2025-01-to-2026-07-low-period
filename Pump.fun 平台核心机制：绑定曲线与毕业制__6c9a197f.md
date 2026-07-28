---
title: "Pump.fun 平台核心机制：绑定曲线与毕业制"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Sol链上王洪文币是否存在__9831ebe6-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Sol链上王洪文币是否存在__9831ebe6-0|Sol链上王洪文币是否存在__9831ebe6-0]]"
source_range: "lines 301-461"
tags:
  - ai-chat
  - crypto
  - pump-fun
  - bonding-curve
  - Solana
---

# Pump.fun 平台核心机制：绑定曲线与毕业制

Pump.fun 基于 Solana 构建，采用绑定曲线（bonding curve）机制：新代币创建后的所有买卖均对该曲线进行交易，价格由曲线中 SOL 储备量数学决定。当代币市值达到特定阈值后，会「毕业」至 PumpSwap（集成 AMM），获得传统流动性池。绑定曲线交易费通常为 1.25%。

- 依据：CoinMarketCap AI 页面详细描述了绑定曲线、毕业机制和 1.25% 费率
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Sol链上王洪文币是否存在__9831ebe6-0|Sol链上王洪文币是否存在__9831ebe6-0]]
