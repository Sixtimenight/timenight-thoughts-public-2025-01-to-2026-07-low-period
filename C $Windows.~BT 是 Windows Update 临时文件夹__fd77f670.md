---
title: "C:\\$Windows.~BT 是 Windows Update 临时文件夹"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0|Windows 11安装程序卡住__37aec47f-0]]"
source_range: "lines 301-413"
tags:
  - ai-chat
  - windows-update
  - cleanup
  - disk-space
---

# C:\$Windows.~BT 是 Windows Update 临时文件夹

该文件夹是 Windows 更新过程中生成的临时备份目录，清理它可释放磁盘空间。删除操作可能耗时较长（文件多时），需等待命令提示符回到 PS C:\Users\xxx> 提示符才算完成，期间不要关闭窗口。

- 依据：Claude 34 解释命令在后台慢速执行，需等待光标回到提示符；文件夹名 $Windows.~BT 是 Windows 更新相关路径
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Windows 11安装程序卡住__37aec47f-0|Windows 11安装程序卡住__37aec47f-0]]
