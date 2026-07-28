---
title: "POL锅是PVZ泳池无尽答案无炮的核心BUG花盆"
platform: "doubao"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016.md"
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016|主对话完整版-32-消息31017-32016]]"
source_range: "lines 20176-20475"
tags:
  - ai-chat
  - pvz
  - game-mechanics
  - needs-verification
---

# POL锅是PVZ泳池无尽答案无炮的核心BUG花盆

POL = Pool Pot（泳池花盆），利用底层栈位BUG改造的特殊花盆，栈位优先级极高，专门用于水路布局勾引蹦极僵尸。蹦极抓走POL锅后本体判定不消失，贴图永久保留，同时会触发旁边FRS甲亢窝瓜的重压判定反杀蹦极。

- 依据：消息31951中关于POL锅的详细机制说明
- 来源：[[10-思考/AI对话归档/10-对话/Doubao/主对话完整版/主对话完整版-32-消息31017-32016|主对话完整版-32-消息31017-32016]]
