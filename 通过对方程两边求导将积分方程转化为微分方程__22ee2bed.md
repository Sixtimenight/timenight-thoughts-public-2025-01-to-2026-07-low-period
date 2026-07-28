---
title: "通过对方程两边求导将积分方程转化为微分方程"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Function derivation using integration.__a10764f32f.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Function derivation using integration.__a10764f32f|Function derivation using integration.__a10764f32f]]"
source_range: "lines 1-255"
tags:
  - ai-chat
  - integral-equation
  - ode
  - integrating-factor
---

# 通过对方程两边求导将积分方程转化为微分方程

求解形如 f(x) = x² + ∫₀ˣ (x²-t²)f'(t) dt 的积分方程时，可对两边关于 x 求导，将其转化为一阶线性微分方程 f'(x) - 2xf(x) = 2x - 2xf(0)，再用积分因子法求解。积分因子为 μ(x) = e^(-x²)。

- 依据：ChatGPT 1 和 ChatGPT 3 中从原方程到微分方程的转换及求解过程
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Function derivation using integration.__a10764f32f|Function derivation using integration.__a10764f32f]]
