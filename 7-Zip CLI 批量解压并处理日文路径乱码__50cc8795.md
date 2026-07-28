---
title: "7-Zip CLI 批量解压并处理日文路径乱码"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - 7-zip
  - batch-script
  - encoding
  - japanese-filenames
---

# 7-Zip CLI 批量解压并处理日文路径乱码

用 7-Zip 命令行批量解压时，先执行 `chcp 65001` 切换 UTF-8 编码避免日文/中文路径乱码。使用 `7z.exe e` 参数将所有文件平铺到目标文件夹（不保留子目录），`-y` 参数自动确认覆盖。批处理脚本示例：`for %%f in ("源目录\*.zip") do ("7z.exe" e "%%f" -o"目标目录" -y)`。

- 依据：对话中 Claude 4 提供的 bat 脚本，包含 chcp 65001 和 e 参数说明
- 来源：[[10-思考/AI对话归档/10-对话/Claude/批量解压压缩包到单个文件夹__43e5b29a-1|批量解压压缩包到单个文件夹__43e5b29a-1]]
