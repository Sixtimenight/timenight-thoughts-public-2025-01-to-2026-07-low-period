---
title: "DeFi 钱包余额不显示的排查步骤"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Aave app切换到Sepolia环境__d5b5723e-2.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Aave app切换到Sepolia环境__d5b5723e-2|Aave app切换到Sepolia环境__d5b5723e-2]]"
source_range: "lines 1-207"
tags:
  - ai-chat
  - troubleshooting
  - metamask
  - defi
  - wallet-connection
---

# DeFi 钱包余额不显示的排查步骤

当钱包已切换到正确网络但 DeFi 页面余额仍显示 0 时：1) 硬刷新页面（Ctrl+Shift+R）；2) 断开钱包连接后重新连接，确认授权弹窗中选择的网络正确；3) 检查 MetaMask 已连接网站列表中该站点是否有对应网络的授权；4) 尝试无痕模式重新连接。

- 依据：Claude 在多条消息中逐步排查了余额不显示的问题，最终建议检查 MetaMask 网络权限和尝试无痕模式
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Aave app切换到Sepolia环境__d5b5723e-2|Aave app切换到Sepolia环境__d5b5723e-2]]
