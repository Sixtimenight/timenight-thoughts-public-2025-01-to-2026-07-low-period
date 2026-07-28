---
title: "多视角图像重建可用于模糊人像修复"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/模糊合照人像高清修复__48f42d6c-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/模糊合照人像高清修复__48f42d6c-8|模糊合照人像高清修复__48f42d6c-8]]"
source_range: "lines 1-150"
tags:
  - ai-chat
  - computer-vision
  - needs-verification
---

# 多视角图像重建可用于模糊人像修复

利用多张不同角度的模糊照片，通过 3D 建模重建面部结构再渲染高清正面图，是真实存在的技术方向。可用工具包括 Stable Diffusion + ControlNet、InsightFace/GFPGAN 多图融合、MyHeritage Photo Enhancer 等。但若原图人脸区域低于 50px，结果本质是 AI 推测，可能存在偏差。

- 依据：Claude 在消息 019e7b7a-4311 中介绍了多视角图像重建/3D面部重建的原理、工具和局限。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/模糊合照人像高清修复__48f42d6c-8|模糊合照人像高清修复__48f42d6c-8]]
