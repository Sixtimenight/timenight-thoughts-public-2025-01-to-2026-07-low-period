---
title: "华为路由器 iOS SSL 证书警告的成因"
platform: "grok"
source_conversation: "10-思考/AI对话归档/10-对话/Grok/华为路由器 iOS SSL 证书警告__2e27889e-9.md"
source_note: "[[10-思考/AI对话归档/10-对话/Grok/华为路由器 iOS SSL 证书警告__2e27889e-9|华为路由器 iOS SSL 证书警告__2e27889e-9]]"
source_range: "lines 1-109"
tags:
  - ai-chat
  - grok
  - needs-verification
---

# 华为路由器 iOS SSL 证书警告的成因

iOS 检测到网络中 "link.home" 域名的 SSL 证书无效，怀疑存在中间人攻击或网络被篡改，因此发出警告。华为家用路由器（尤其是运营商定制版）的管理界面常使用自签名证书，iOS 不信任该证书，从而触发弹窗。

- 依据：Grok 在对话中解释了 link.home 是华为路由器管理界面常用域名，自签名证书不被苹果信任
- 来源：[[10-思考/AI对话归档/10-对话/Grok/华为路由器 iOS SSL 证书警告__2e27889e-9|华为路由器 iOS SSL 证书警告__2e27889e-9]]
