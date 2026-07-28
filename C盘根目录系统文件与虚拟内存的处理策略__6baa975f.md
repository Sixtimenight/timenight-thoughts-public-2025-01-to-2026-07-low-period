---
title: "C盘根目录系统文件与虚拟内存的处理策略"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/C盘优化方法__f3ce8ea1-8.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/C盘优化方法__f3ce8ea1-8|C盘优化方法__f3ce8ea1-8]]"
source_range: "lines 1-153"
tags:
  - ai-chat
  - os-configuration
---

# C盘根目录系统文件与虚拟内存的处理策略

C盘根目录下的系统文件需区分对待：hiberfil.sys（休眠文件）可通过关闭休眠功能释放空间；pagefile.sys（虚拟内存）建议迁移到其他磁盘；swapfile.sys 为系统核心文件不可删除。程序安装目录（Program Files）应通过卸载软件而非直接删除文件夹来清理。

- 依据：Windows根目录下的目录能删吗表格
- 来源：[[10-思考/AI对话归档/10-对话/Claude/C盘优化方法__f3ce8ea1-8|C盘优化方法__f3ce8ea1-8]]
