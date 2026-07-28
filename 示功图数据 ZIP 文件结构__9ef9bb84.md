---
title: "示功图数据 ZIP 文件结构"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/柴油机台架测试实验指导审阅__2bdc6b0b-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/柴油机台架测试实验指导审阅__2bdc6b0b-a|柴油机台架测试实验指导审阅__2bdc6b0b-a]]"
source_range: "lines 601-900"
tags:
  - ai-chat
  - data-structure
  - experiment
---

# 示功图数据 ZIP 文件结构

示功图数据.zip 包含 4 组负荷工况（负荷特性 1~4），每组有两个 CSV：缸压文件（曲柄转角 vs 缸压，用于画 p-φ/p-V 图）和平均指示压力文件（含燃烧始点和各负荷 pmi 值）。四组重复测量结果彼此接近，可取平均提高精度。

- 依据：bash_tool 解压并查看 CSV 内容，确认文件组织结构和字段
- 来源：[[10-思考/AI对话归档/10-对话/Claude/柴油机台架测试实验指导审阅__2bdc6b0b-a|柴油机台架测试实验指导审阅__2bdc6b0b-a]]
