---
title: "pip 搜不到库时需排查库名拼写与大小写"
platform: "deepseek"
source_conversation: "10-思考/AI对话归档/10-对话/DeepSeek/pip搜索库失败原因及解决方法__c9af06ce-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/DeepSeek/pip搜索库失败原因及解决方法__c9af06ce-4|pip搜索库失败原因及解决方法__c9af06ce-4]]"
source_range: "lines 1-75"
tags:
  - ai-chat
  - python
  - pip
---

# pip 搜不到库时需排查库名拼写与大小写

PyPI 上的库名可能与用户输入的拼写不一致（如 `requests` 正确，`request` 错误）。PyPI 不区分大小写，但拼写必须完全一致。解决方案是在 PyPI 官网确认库的正确名称后再安装。

- 依据：untrusted_transcript 中第 2 节说明库名拼写错误是搜不到库的原因之一
- 来源：[[10-思考/AI对话归档/10-对话/DeepSeek/pip搜索库失败原因及解决方法__c9af06ce-4|pip搜索库失败原因及解决方法__c9af06ce-4]]
