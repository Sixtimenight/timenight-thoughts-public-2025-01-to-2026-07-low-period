---
title: "宿主机高负载会触发机房对 Hysteria2 的限制"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/给__cca8750646.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/给__cca8750646|给__cca8750646]]"
source_range: "lines 1-100"
tags:
  - ai-chat
  - networking
  - needs-verification
---

# 宿主机高负载会触发机房对 Hysteria2 的限制

在 RackNerd 等虚拟主机上运行 Hysteria2 时，暴力发包会导致 CPU 占用飙升，进而触发机房的负载保护机制，造成连接被短暂限制。合理的优化方法是在配置中将上下行带宽限制在 100Mbps 左右，以平衡速度与稳定性。

- 依据：RackNerd 的机器如果负载过高（Hy2 暴力发包时 CPU 占用会跳），可能会被机房短暂限制。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/给__cca8750646|给__cca8750646]]
