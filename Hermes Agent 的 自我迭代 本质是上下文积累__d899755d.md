---
title: "Hermes Agent 的\"自我迭代\"本质是上下文积累"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/💬 好像现在已经有很多人在准备把自己的思考都终身存储，并且搞成一…__33106b7d-5.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/💬 好像现在已经有很多人在准备把自己的思考都终身存储，并且搞成一…__33106b7d-5|💬 好像现在已经有很多人在准备把自己的思考都终身存储，并且搞成一…__33106b7d-5]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - ai-agents
  - hermes-agent
---

# Hermes Agent 的"自我迭代"本质是上下文积累

Nous Research 于 2026 年 2 月 25 日发布 Hermes Agent，7 周突破 95,000 GitHub stars。其"自我迭代"指：完成任务后留下持久记忆、修正偏好、可复用技能、可搜索会话轨迹——不需要秘密重训模型，而是把人类的反复引导转化为结构化上下文供未来调用。配套项目 hermes-agent-self-evolution（ICLR 2026 Oral，MIT 出品）用 DSPy + GEPA 自动优化 skills、prompts 和 agent 自身代码。关键区别：这是上下文积累，不是真正的权重修改。

- 依据：Claude 搜索后梳理了 Hermes Agent 的核心机制：持久记忆、技能创建、会话轨迹检索，并明确指出其本质是上下文积累而非权重修改。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/💬 好像现在已经有很多人在准备把自己的思考都终身存储，并且搞成一…__33106b7d-5|💬 好像现在已经有很多人在准备把自己的思考都终身存储，并且搞成一…__33106b7d-5]]
