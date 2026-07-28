---
title: "合并Word文档时需同步更新_rels/document.xml.rels中的关系ID"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1|Word复制整页内容到其他文件__eac75d39-1]]"
source_range: "lines 301-550"
tags:
  - ai-chat
  - docx-merge
  - xml-manipulation
  - needs-verification
---

# 合并Word文档时需同步更新_rels/document.xml.rels中的关系ID

当把封面文件的资源（footer、image等）复制到目标文件时，必须更新rels文件添加新的Relationship条目，并将document.xml中对应的rId引用做替换，否则资源链接断裂。封面rId8是图片、氢气rId8是header，直接全局替换会误伤目标文件原有的header引用。

- 依据：Transcript中先复制footer1/footer2/image到hydrogen_unpacked/word/，然后在rels文件中添加rId11/rId12/rId13，并替换document.xml中封面部分使用的rId9→rId11、rId10→rId12、rId8→rId13。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Word复制整页内容到其他文件__eac75d39-1|Word复制整页内容到其他文件__eac75d39-1]]
