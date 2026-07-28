---
type: card
title: "PowerShell 创建目录时路径必须包含新目录名"
created: 2026-07-27
updated: 2026-07-27
source_platform:
  - Doubao
source_note: "[[10-思考/AI对话归档/10-对话/Doubao/PowerShell创建目录命令解析__38421387|PowerShell创建目录命令解析]]"
source_conversation: "10-思考/AI对话归档/10-对话/Doubao/PowerShell创建目录命令解析__38421387.md"
tags:
  - card
  - powershell
  - filesystem
status: evergreen
---

# PowerShell 创建目录时路径必须包含新目录名

`New-Item -ItemType Directory -Path 'D:\\'` 指向的是已经存在的 D 盘根目录，并不会在其中创建一个“新文件夹”。创建目录时，`-Path` 必须写到目标目录本身，例如 `D:\\Projects\\demo`。

```powershell
# 目标不存在时创建；父级 D:\Projects 必须已存在
New-Item -ItemType Directory -Path 'D:\Projects\demo'

# 重复执行可接受已存在项，适合幂等初始化
New-Item -ItemType Directory -Path 'D:\Projects\demo' -Force
```

## 先确认的条件

- `D:` 驱动器和父目录必须存在且当前用户有写入权限；`-Force` 不是绕过驱动器不存在或权限不足的手段。
- 路径含空格或特殊字符时用单引号/双引号包裹；不要因解释器把空格拆成多个参数而创建错位置。
- `ni` 是 `New-Item` 的别名，交互式使用可以，但脚本或教程中写全称更清楚。

## 对话中的错误更正

原对话把 `D:\` 解读为“在 D 盘根目录创建新文件夹”，并暗示 `-Force` 会自动创建缺失父目录。前者是已有根目录，后者也不应被当作递归建目录的保证；需要多级路径时，应逐级确保父目录存在或使用专门的递归/路径构建逻辑并验证结果。

## 来源

- 来源：[[10-思考/AI对话归档/10-对话/Doubao/PowerShell创建目录命令解析__38421387|PowerShell创建目录命令解析]]
- 平台：Doubao
- 原始对话：[[10-思考/AI对话归档/10-对话/Doubao/PowerShell创建目录命令解析__38421387|PowerShell创建目录命令解析__38421387.md]]

## 关联

- [[Windows 路径配置同时要处理文本编码和 TOML 转义]]
