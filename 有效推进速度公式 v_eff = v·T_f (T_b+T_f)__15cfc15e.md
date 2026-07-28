---
title: "有效推进速度公式 v_eff = v·T_f/(T_b+T_f)"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/玉米投手黄油锁定僵尸的轨迹分析__14ed8ebb-f.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/玉米投手黄油锁定僵尸的轨迹分析__14ed8ebb-f|玉米投手黄油锁定僵尸的轨迹分析__14ed8ebb-f]]"
source_range: "lines 1-155"
tags:
  - ai-chat
  - pvz-mechanics
  - kinematics
  - hybrid-automaton
---

# 有效推进速度公式 v_eff = v·T_f/(T_b+T_f)

每个蛙跳周期 T_c = T_b + T_f，整体前进 Δx = v·T_f，因此有效推进速度 v_eff = v·T_f/(T_b+T_f)。考虑发射间隔离散性后可修正为 v_eff = v·(T_f + 1/2R)/(T_b + T_f + 1/2R)。当 T_f ≪ T_b 时，v_eff 对 T_f 近似线性，飞行时间是主要漏走来源。

- 依据：Claude 回复中周期推演与有效推进速度公式部分
- 来源：[[10-思考/AI对话归档/10-对话/Claude/玉米投手黄油锁定僵尸的轨迹分析__14ed8ebb-f|玉米投手黄油锁定僵尸的轨迹分析__14ed8ebb-f]]
