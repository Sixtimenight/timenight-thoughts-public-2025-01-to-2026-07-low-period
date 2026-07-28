---
title: "RPC连接失败时需排查本地代理是否放行"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/添加Sepolia测试网络__ce6f12c2-6.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/添加Sepolia测试网络__ce6f12c2-6|添加Sepolia测试网络__ce6f12c2-6]]"
source_range: "lines 1-110"
tags:
  - ai-chat
  - crypto-wallet
  - needs-verification
---

# RPC连接失败时需排查本地代理是否放行

如果替换为可靠RPC后仍报错，可能是本地网络代理阻止了直连。需确认代理软件设置为全局模式，或确保钱包的RPC域名未被代理拦截。RPC端点需要直接网络访问才能成功拉取链ID和同步数据。

- 依据：Claude指出如果依然报错，大概率是代理/网络问题，需确认代理设置。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/添加Sepolia测试网络__ce6f12c2-6|添加Sepolia测试网络__ce6f12c2-6]]
