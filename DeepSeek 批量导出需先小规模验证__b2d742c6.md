---
title: "DeepSeek 批量导出需先小规模验证"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/分支 · 保存对话到Obsidian__42426ded2f.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/分支 · 保存对话到Obsidian__42426ded2f|分支 · 保存对话到Obsidian__42426ded2f]]"
source_range: "lines 301-600"
tags:
  - ai-chat
  - deepseek
  - data-export
---

# DeepSeek 批量导出需先小规模验证

DeepSeek 没有官方整账户导出承诺，主要依赖开源插件或油猴脚本。实际操作时不要第一次就全选几百条，应先导出普通短对话、含公式代码的长对话、含图片/联网搜索的对话三类进行测试，确认无误后再批量跑。

- 依据：ChatGPT 7 给出具体验证三类对话的检查清单：漏消息、角色颠倒、公式损坏、代码块丢失、长对话被截断、图片只剩失效链接。
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/分支 · 保存对话到Obsidian__42426ded2f|分支 · 保存对话到Obsidian__42426ded2f]]
