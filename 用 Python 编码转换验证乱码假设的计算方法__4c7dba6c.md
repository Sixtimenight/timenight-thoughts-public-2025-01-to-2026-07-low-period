---
title: "用 Python 编码转换验证乱码假设的计算方法"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - debugging
  - encoding
  - python
  - needs-verification
---

# 用 Python 编码转换验证乱码假设的计算方法

将疑似原始文本按 UTF-8 编码得到字节流，再用目标错误编码（如 gbk/gb18030）解码，观察是否复现乱码结果。可通过对比解码后字符串与 config 中出现的乱码是否一致来确认编码错配假设。注意：UTF-8 字节直接解码为 GBK 通常会抛异常，需用 gb18030（更宽松的编码）才能成功解码并观察到乱码。

- 依据：对话中 Claude 先用 gbk/gb2312 解码失败，再用 gb18030 成功解码并匹配 config 中的乱码字符串。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Codex 问题排查__1f36bf9c-d|Codex 问题排查__1f36bf9c-d]]
