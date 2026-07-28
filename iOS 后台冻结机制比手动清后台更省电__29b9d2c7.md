---
title: "iOS 后台冻结机制比手动清后台更省电"
platform: "chatgpt"
source_conversation: "10-思考/AI对话归档/10-对话/ChatGPT/Safari 图标含义__c16fb3d8f1.md"
source_note: "[[10-思考/AI对话归档/10-对话/ChatGPT/Safari 图标含义__c16fb3d8f1|Safari 图标含义__c16fb3d8f1]]"
source_range: "lines 1-219"
tags:
  - ai-chat
  - ios
  - battery
---

# iOS 后台冻结机制比手动清后台更省电

iOS 将退出的应用冻结在内存中而非持续在后台运行，因此不消耗 CPU 和电量。手动清理后台反而会导致应用重新加载，增加 CPU、网络和磁盘消耗，从而更费电。只有导航、音频、通话等少数受系统授权的应用才在后台活跃。

- 依据：iOS 基本「不用」清后台... 上滑退出 App 只是冻结在内存里... 清后台反而可能更费电... App 再次打开 → 重新加载 → 更耗电
- 来源：[[10-思考/AI对话归档/10-对话/ChatGPT/Safari 图标含义__c16fb3d8f1|Safari 图标含义__c16fb3d8f1]]
