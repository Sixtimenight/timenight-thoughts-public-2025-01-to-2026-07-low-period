---
title: "特殊字符（如+或@）不能替代路径中的空格"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/Attached 1 file. - [image_9b5bea.png](image_9b5bea-ec53d28f171a2bf4.png)__de9043090d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/Attached 1 file. - [image_9b5bea.png](image_9b5bea-ec53d28f171a2bf4.png)__de9043090d|Attached 1 file. - [image_9b5bea.png](image_9b5bea-ec53d28f171a2bf4.png)__de9043090d]]"
source_range: "lines 1-41"
tags:
  - ai-chat
  - terminal
  - shell
---

# 特殊字符（如+或@）不能替代路径中的空格

在终端路径中，`+` 或 `@` 等特殊字符不能作为空格的替代符。系统会将其视为路径名的一部分，如果实际目录名不包含这些字符，就会导致找不到路径的错误。

- 依据：Gemini 排除了 `cd My+Folder` 和 `cd @My Folder` 选项，说明 `+` 和 `@` 无法替代空格。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/Attached 1 file. - [image_9b5bea.png](image_9b5bea-ec53d28f171a2bf4.png)__de9043090d|Attached 1 file. - [image_9b5bea.png](image_9b5bea-ec53d28f171a2bf4.png)__de9043090d]]
