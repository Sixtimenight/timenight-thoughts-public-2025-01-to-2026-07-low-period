---
title: "MSYS2/MinGW的Python可能覆盖系统PATH中的python命令"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Python缺少requests模块错误__c830849b-7.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Python缺少requests模块错误__c830849b-7|Python缺少requests模块错误__c830849b-7]]"
source_range: "lines 1-163"
tags:
  - ai-chat
  - python
  - windows
  - path
  - msys2
---

# MSYS2/MinGW的Python可能覆盖系统PATH中的python命令

MSYS2/MinGW安装后其`python.exe`可能被加入系统PATH且排在前面，导致`python`命令实际调用的是MSYS2版本而非Windows原生Python。MSYS2的Python通常没有pip。解决方案是用完整路径调用正确的Python，如`& "C:\Users\...\Microsoft\WindowsApps\python3.11.exe" script.py`，或使用`py -3.11`命令。

- 依据：用户运行`python -m pip install requests`时显示`D:\msys64\mingw64\bin\python.exe: No module named pip`，确认是MSYS2 Python被优先调用。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Python缺少requests模块错误__c830849b-7|Python缺少requests模块错误__c830849b-7]]
