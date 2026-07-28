---
title: "NumPy与SciPy导入方式差异源于设计哲学"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/Python积分库使用指南__b3712874-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/Python积分库使用指南__b3712874-8|Python积分库使用指南__b3712874-8]]"
source_range: "lines 1-296"
tags:
  - ai-chat
---

# NumPy与SciPy导入方式差异源于设计哲学

NumPy功能集中，顶层命名空间直接暴露核心数组与数学函数，适合`import numpy as np`；SciPy功能分散，按积分、优化等子模块组织，适合`from scipy.submodule import ...`以减少内存占用和避免命名冲突。

- 依据：消息6对比了NumPy和SciPy的设计哲学与导入习惯。
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/Python积分库使用指南__b3712874-8|Python积分库使用指南__b3712874-8]]
