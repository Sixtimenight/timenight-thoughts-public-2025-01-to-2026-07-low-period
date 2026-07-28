---
title: "Shadowrocket 全局代理模式比配置模式更费流量"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/节省节点流量的方法__1f49120b-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/节省节点流量的方法__1f49120b-f|节省节点流量的方法__1f49120b-f]]"
source_range: "lines 1-63"
tags:
  - ai-chat
  - proxy
  - shadowrocket
  - traffic-optimization
---

# Shadowrocket 全局代理模式比配置模式更费流量

Shadowrocket 的「代理」模式（全局代理）会将所有流量路由至代理节点，导致流量消耗最大化。切换至「配置」模式后，规则文件可区分国内流量（直连）与需翻墙流量（走代理），从而显著降低节点流量消耗。

- 依据：Claude 在对话中指出全局代理模式是最费流量的模式，配置模式可节省 50–70% 节点流量。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/节省节点流量的方法__1f49120b-f|节省节点流量的方法__1f49120b-f]]
