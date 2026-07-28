---
title: "TUN 模式与全局代理模式是不同维度的设置"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/微软商店梯子连接问题__1333bc9f-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/微软商店梯子连接问题__1333bc9f-4|微软商店梯子连接问题__1333bc9f-4]]"
source_range: "lines 1-164"
tags:
  - ai-chat
  - clash
  - tun-mode
  - proxy
  - networking
---

# TUN 模式与全局代理模式是不同维度的设置

TUN 模式在网络栈层面创建虚拟网卡接管所有应用流量（包括 UWP），控制的是"哪些应用被捕获"；全局模式是 Clash 的分流策略，控制"流量是否全走代理节点"。二者正交，可组合使用。TUN + 规则模式即可让 UWP 走代理又保留分流规则，无需开全局。

- 依据：Claude 对比系统代理/TUN/全局三种模式，说明 TUN 不等于全局代理，开 TUN 后流量仍按规则分流。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/微软商店梯子连接问题__1333bc9f-4|微软商店梯子连接问题__1333bc9f-4]]
