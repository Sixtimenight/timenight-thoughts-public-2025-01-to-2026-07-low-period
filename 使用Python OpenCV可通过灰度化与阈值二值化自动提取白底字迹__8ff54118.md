---
title: "使用Python OpenCV可通过灰度化与阈值二值化自动提取白底字迹"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/提取白底字迹__277d15e0ac.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/提取白底字迹__277d15e0ac|提取白底字迹__277d15e0ac]]"
source_range: "lines 1-72"
tags:
  - ai-chat
---

# 使用Python OpenCV可通过灰度化与阈值二值化自动提取白底字迹

读取图像转为灰度后，应用阈值二值化，将像素值高于阈值的转为白色，低于的转为黑色，从而实现背景去除与字迹提取，阈值需根据实际图像调整。

- 依据：ChatGPT提供了使用OpenCV进行阈值处理的Python代码示例
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/提取白底字迹__277d15e0ac|提取白底字迹__277d15e0ac]]
