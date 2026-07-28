---
title: "推理报错 `import torch` 失败通常是 Python 环境不匹配"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]"
source_range: "lines 451-750"
tags:
  - ai-chat
  - troubleshooting
  - python-env
---

# 推理报错 `import torch` 失败通常是 Python 环境不匹配

训练能跑但推理报 `import torch` 错误，说明推理使用的 python 不是训练时激活的那个 python。常见原因是 `.bat` 文件里直接写 `python`，走的是系统 PATH 而非 conda/venv 中的 python。验证方法是在训练环境里执行 `python -c "import sys; print(sys.executable)"` 记下路径，然后修改 bat 文件把 `python webui.py` 替换为完整路径如 `D:\conda\envs\sovits\python.exe webui.py`，90% 情况可解决。不需要重装 CUDA 或重配环境。

- 依据：untrusted_transcript 第451-750行：分析了 `import torch` 报错的根本原因是推理与训练使用了不同的 python，并给出了验证与修复步骤。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/SoVITS 语音合成故障排查__643437c5ef|SoVITS 语音合成故障排查__643437c5ef]]
