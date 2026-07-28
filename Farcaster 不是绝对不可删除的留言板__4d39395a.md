---
title: "Farcaster 不是绝对不可删除的留言板"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Farcaster 作为永久留言板的可行性__94ec461c-4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Farcaster 作为永久留言板的可行性__94ec461c-4|Farcaster 作为永久留言板的可行性__94ec461c-4]]"
source_range: "lines 1-79"
tags:
  - ai-chat
  - farcaster
  - decentralized-social
---

# Farcaster 不是绝对不可删除的留言板

Farcaster 作为去中心化社交协议，依靠多 Hub 节点同步和链上身份锚定提供强抗审查能力，但用户仍可主动删除自己的 cast，删除指令会同步到所有 Hub；且 Hub 对每个账户有存储上限（storage units），超限旧内容可能被剪枝。

- 依据：untrusted_transcript 中 Claude 明确说明用户可删除 cast、删除指令跨 Hub 传播、Hub 有 per-account storage limits 且可能 prune
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Farcaster 作为永久留言板的可行性__94ec461c-4|Farcaster 作为永久留言板的可行性__94ec461c-4]]
