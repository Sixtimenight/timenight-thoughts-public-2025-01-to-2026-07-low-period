---
title: "推理部署优先选LibTorch或ONNX Runtime，训练仍应留在Python"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/神经网络与张量网络原理对比__46cdcef4-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/神经网络与张量网络原理对比__46cdcef4-9|神经网络与张量网络原理对比__46cdcef4-9]]"
source_range: "lines 301-438"
tags:
  - ai-chat
  - deployment
---

# 推理部署优先选LibTorch或ONNX Runtime，训练仍应留在Python

在C++环境中，优先使用LibTorch或ONNX Runtime进行模型推理以避免重复造轮子；若追求极致性能或嵌入式部署，可结合ONNX与TensorRT。但GPT的训练场景不建议用C++实现，Python的PyTorch/TensorFlow API更高效。

- 依据：transcript explicitly advises LibTorch/ONNX for inference and warns against C++ for training
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/神经网络与张量网络原理对比__46cdcef4-9|神经网络与张量网络原理对比__46cdcef4-9]]
