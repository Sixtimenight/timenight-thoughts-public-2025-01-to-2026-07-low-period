---
title: "SciPy推荐按需从子模块导入函数"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/Python积分库使用指南__b3712874-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/Python积分库使用指南__b3712874-8|Python积分库使用指南__b3712874-8]]"
source_range: "lines 1-296"
tags:
  - ai-chat
---

# SciPy推荐按需从子模块导入函数

引用SciPy时推荐使用`from scipy.submodule import function`（如`from scipy.integrate import quad`），避免直接导入整个scipy库导致内存占用和命名冲突。直接`import scipy`需通过`scipy.submodule.function`调用，不够简洁。

- 依据：消息4详细说明了SciPy的导入方式并推荐按需导入。
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/Python积分库使用指南__b3712874-8|Python积分库使用指南__b3712874-8]]
