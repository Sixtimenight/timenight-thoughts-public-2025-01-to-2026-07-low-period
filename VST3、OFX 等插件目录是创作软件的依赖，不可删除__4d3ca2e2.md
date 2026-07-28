---
title: "VST3、OFX 等插件目录是创作软件的依赖，不可删除"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]"
source_range: "lines 1501-1675"
tags:
  - ai-chat
  - windows-software
  - cleanup
---

# VST3、OFX 等插件目录是创作软件的依赖，不可删除

VST3 目录是 FL Studio、VEGAS 等音频/视频创作软件的插件接口目录，OFX 目录是 Boris FX Sapphire 和 VEGAS 的插件接口，删除这些目录会导致相关软件功能损坏，即使主软件厂商已卸载也不应手动删除这些共享插件目录。

- 依据：Claude 40 明确指出 VST3 和 OFX 为创作软件依赖不可删除
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量清理Windows软件的代码方法__3b964d22-a|批量清理Windows软件的代码方法__3b964d22-a]]
