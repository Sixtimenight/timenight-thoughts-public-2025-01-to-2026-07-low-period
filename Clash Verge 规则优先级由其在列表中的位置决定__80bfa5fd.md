---
title: "Clash Verge 规则优先级由其在列表中的位置决定"
platform: "gemini"
source_conversation: "10-思考/AI对话归档/10-对话/Gemini/这个不行，我的Clash Verge对覆写没有反应，编辑文件才行。编辑文件用加上单引号__4e51986cc4.md"
source_note: "[[10-思考/AI对话归档/10-对话/Gemini/这个不行，我的Clash Verge对覆写没有反应，编辑文件才行。编辑文件用加上单引号__4e51986cc4|这个不行，我的Clash Verge对覆写没有反应，编辑文件才行。编辑文件用加上单引号__4e51986cc4]]"
source_range: "lines 1-67"
tags:
  - ai-chat
---

# Clash Verge 规则优先级由其在列表中的位置决定

Clash Verge 配置文件中 rules 列表的优先级从上到下递减，新插入的规则必须放在列表最顶端才能获得最高优先级，从而避免被后续规则拦截。这是一种通用的规则匹配逻辑。

- 依据：必须把新规则加在 rules: 列表的最前面，这样优先级才是最高的，不会被后面的规则拦截。
- 来源：[[10-思考/AI对话归档/10-对话/Gemini/这个不行，我的Clash Verge对覆写没有反应，编辑文件才行。编辑文件用加上单引号__4e51986cc4|这个不行，我的Clash Verge对覆写没有反应，编辑文件才行。编辑文件用加上单引号__4e51986cc4]]
