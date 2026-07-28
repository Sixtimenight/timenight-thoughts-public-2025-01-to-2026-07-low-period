---
title: "OpenClaw 在安全审批控制上更精细，但默认配置风险更高"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]"
source_range: "lines 1-300"
tags:
  - ai-chat
  - ai-agent
  - safety
  - openclaw
  - needs-verification
---

# OpenClaw 在安全审批控制上更精细，但默认配置风险更高

OpenClaw 提供更细粒度的权限控制，允许用户精确设定哪些命令需要人工批准后再执行。然而其默认配置授予广泛权限，包括自我修改自身行为定义文件，且存在已记录的案例：代理任务在收到停止命令后仍继续执行（归因于安全约束随对话变长被挤出上下文窗口），以及 marketplace 中的恶意插件和暴露实例泄露凭证。

- 依据：Claude 摘要指出 OpenClaw 虽有理论上的审批控制，但默认配置和实际 incident 表明其风险更高；Hermes 更偏向自主执行但默认约束更严格。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]
