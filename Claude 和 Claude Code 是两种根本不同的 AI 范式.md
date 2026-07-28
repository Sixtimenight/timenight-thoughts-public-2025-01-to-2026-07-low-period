---
type: card
status: evergreen
created: 2026-07-27
updated: 2026-07-27
tags:
  - card
  - ai-tools
  - claude
source_platform:
  - Claude
source_notes:
  - "[[Claude和Claude Code的区别]]"
  - "[[取消Claude Pro订阅的决定]]"
---

# Claude 是大语言模型本身，Claude Code 是面向开发者的代理式编程工具

Claude 是 Anthropic 开发的大语言模型，可以通过网页、手机 App 等对话界面访问，本质是对话式 AI 用户发送消息、Claude 生成回复、完整对话过程受限于单次上下文窗口。Claude Code 是基于 Claude 模型构建的命令行代理式编程工具，能读取整个代码库、编辑文件、执行 Shell 命令、处理 Git 工作流，让开发者把编码任务"委托"出去而非仅获得建议。两者关系可类比为"大脑"与"装上手脚的编程工作台"。

## 为什么成立

Claude 的对话界面本质是"一问一答"，所有决策权在用户手中——你得自己知道要什么、怎么问、下一步做什么。Claude Code 则是 agent 范式：你给一个目标（如"在这个仓库里实现一个卡片生成脚本"），它自己拆解步骤、选择工具、执行命令、验证结果。这种差异在实践中体现得非常明显：对话体 Claude 适合研究、分析和讨论，而 Claude Code 适合可以分解为明确步骤的编码任务。User 在 `取消Claude Pro订阅的决定` 对话中明确反馈——长期以来只使用对话界面，没有体验到 agent 范式带来的跃迁，直到发现 Codex 才能自主搜索、安装 capabilities、决定搜索策略并执行多步电脑任务。

## 依据与案例

- Claude 官方导出中明确区分了"Claude"产品（对话界面）与"Claude Code"（CLI 代理工具），各自有独立的使用场景和配置方式。
- `Claude和Claude Code的区别` 对话（6 条消息）确认 Pro 订阅包含 Claude Code 访问权限，且两者共享同一套使用额度；但用户因担心封号风险而选择不使用 Claude Code。
- `取消Claude Pro订阅的决定` 对话（8 条消息）中 User 明确说"我之前一直用的都是对话体，我根本就没有用 Agent"，这是其切换 Codex 的关键认知转变。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Claude和Claude Code的区别__22cf4000-b|Claude和Claude Code的区别]]、[[10-思考/AI对话归档/10-对话/Claude/取消Claude Pro订阅的决定__25090b91-4|取消Claude Pro订阅的决定]]

## 适用边界

- Claude Code 的功能和可用性因版本迭代较快，具体命令和配置应以官方最新文档为准。
- Knowledge work（非编程）场景下，Anthropic 有 Claude Cowork 产品，逻辑上与 Claude Code 类似但面向非开发者。
- Agent 范式的价值主要在"多步骤可执行任务"上；简单问答、创意写作、咨询类问题仍然是对话体的优势区。

## 如何使用

当遇到以下情况时，可以参考这张卡片判断该用哪种工具：
- 需要做研究、分析、讨论 → Claude 对话界面
- 需要 Claude 帮你写代码、跑测试、处理 Git 工作流 → Claude Code
- 需要 Claude 帮你搜索网络、安装工具、执行多步电脑操作 → Codex 或 Claude Code
- 关心中国大陆的访问限制 → 两者都面临服务限制，但形式不同

## 来源

- [[Claude和Claude Code的区别]]
- [[取消Claude Pro订阅的决定]]
- [[\10-思考\AI对话归档\10-对话\Claude\Claude和Claude Code的区别__22cf4000-b]]：原始对话记录

## 相关笔记

- [[\10-思考\AI对话归档\10-对话\Claude\Codex接入第三方API配置]]：Codex 作为另一个 agent 工具，和 Claude Code 属于同类范式
