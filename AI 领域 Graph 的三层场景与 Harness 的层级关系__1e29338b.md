---
title: "AI 领域 Graph 的三层场景与 Harness 的层级关系"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-34-消息33018-34018.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-34-消息33018-34018|主对话完整版-34-消息33018-34018]]"
source_range: "lines 21326-21625"
tags:
  - ai-chat
  - graph
  - langgraph
  - harness
---

# AI 领域 Graph 的三层场景与 Harness 的层级关系

AI 中 Graph 分三大场景：1）LangGraph 执行流程图（和 Harness 强相关），负责任务步骤、分支、循环、状态流转；2）知识图谱 Knowledge Graph（GraphRAG），用三元组存储实体关系，解决幻觉和事实推理；3）图神经网络 GNN，用图结构数据训练模型处理网状数据。层级关系：LangGraph（执行图）负责流程编排，Harness 包裹在外负责权限、安全、限流、审计、资源约束，完整结构为 Model + LangGraph + Harness = 生产级 Agent。

- 依据：消息 33916 中豆包对 Graph 的完整拆解及与 Harness 的层级关系说明。
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-34-消息33018-34018|主对话完整版-34-消息33018-34018]]
