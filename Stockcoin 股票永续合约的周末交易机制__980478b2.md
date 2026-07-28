---
title: "Stockcoin 股票永续合约的周末交易机制"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/评估BD岗位价值的核心维度__aa1174f5-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/评估BD岗位价值的核心维度__aa1174f5-4|评估BD岗位价值的核心维度__aa1174f5-4]]"
source_range: "lines 701-1000"
tags:
  - ai-chat
  - stockcoin
  - perpetual-contracts
  - trading-mechanics
---

# Stockcoin 股票永续合约的周末交易机制

Stockcoin 做的是股票永续合约（perp），不是真实股票，因此不需要真实股票市场开着才能交易。周末价格参考机制包括：用最后收盘价锁定并窄幅波动、用场外（OTC）或预测市场报价、做市商自行提供流动性并承担价差风险。最大风险点是周末到周一开市的衔接——如果周末有重大消息（关税、地缘冲突），真实股市周一开盘会跳空，但 perp 市场周末已在交易，价差处理考验做市商的风控能力。

- 依据：Claude 28 对用户 27 关于周末盘运作问题的详细解答
- 来源：[[10-思考/AI对话归档/10-对话/Claude/评估BD岗位价值的核心维度__aa1174f5-4|评估BD岗位价值的核心维度__aa1174f5-4]]
