---
title: "BMEP 与台架扭矩的换算关系"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/内燃机机械效率的测定方法__5da7f0c4-c.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/内燃机机械效率的测定方法__5da7f0c4-c|内燃机机械效率的测定方法__5da7f0c4-c]]"
source_range: "lines 751-1050"
tags:
  - ai-chat
  - BMEP
  - torque-conversion
  - diesel-engine
  - formula
---

# BMEP 与台架扭矩的换算关系

BMEP 可由有效功率 Pe 或扭矩 Te 推导：BMEP [bar] = Pe[kW] × n_stroke / (n_cyl × Vd[m³] × n[r/min] / 60) / 1e5，或等价地 BMEP = 2π·Te[N·m]·n_stroke / (Vd·n_cyl) / 1e5。WP4 柴油机参数：缸径 D=0.105 m，行程 S=0.118 m，单缸排量 Vd≈1021.76 cm³，压缩比 ε=17.5，4 缸，四冲程。

- 依据：Claude 12 计算脚本中的 BMEP 推导与 WP4 结构参数
- 来源：[[10-思考/AI对话归档/10-对话/Claude/内燃机机械效率的测定方法__5da7f0c4-c|内燃机机械效率的测定方法__5da7f0c4-c]]
