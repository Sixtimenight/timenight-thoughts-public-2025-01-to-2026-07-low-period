---
title: "按列遍历二维数组统计每列满足条件的元素个数"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/最大最小值寻找__34573736c0.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/最大最小值寻找__34573736c0|最大最小值寻找__34573736c0]]"
source_range: "lines 301-465"
tags:
  - ai-chat
  - programming
  - c-language
  - array-traversal
---

# 按列遍历二维数组统计每列满足条件的元素个数

当需要对二维数组的每一列（课程）独立统计时，外层循环遍历列、内层循环遍历行，这样可以对每门课程分别计数。初始化计数数组为0，遍历过程中判断条件（如成绩<60）并累加，最后按列输出结果。

- 依据：ChatGPT 16 和 18 的代码中，外层循环 j 遍历 SUBJECTS（列），内层循环 i 遍历 STUDENTS（行），对 grades[i][j] < 60 进行计数。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/最大最小值寻找__34573736c0|最大最小值寻找__34573736c0]]
