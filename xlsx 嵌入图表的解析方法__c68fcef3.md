---
title: "xlsx 嵌入图表的解析方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/柴油机台架测试实验指导审阅__2bdc6b0b-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/柴油机台架测试实验指导审阅__2bdc6b0b-a|柴油机台架测试实验指导审阅__2bdc6b0b-a]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - data-processing
  - xlsx
  - chart-extraction
---

# xlsx 嵌入图表的解析方法

Excel 嵌入图表无法通过文本提取读取。正确做法是将 xlsx 当作 ZIP 解压，解析 xl/charts/ 下的 chart*.xml 文件，用正则提取 `<c:title>`、系列名称 `<c:tx>/<a:t>`、以及数据源 `<c:f>` 标签。X 轴数据源指向工作表中的特定行（如 `$B$1:$M$1`），从而确定横坐标含义。

- 依据：Claude 通过 unzip 绘图数据.xlsx 并解析 xl/charts/chart*.xml，确认6张散点图的X轴数据源为负荷率行 B1:M1 和推进特性行 B39:K39
- 来源：[[10-思考/AI对话归档/10-对话/Claude/柴油机台架测试实验指导审阅__2bdc6b0b-a|柴油机台架测试实验指导审阅__2bdc6b0b-a]]
