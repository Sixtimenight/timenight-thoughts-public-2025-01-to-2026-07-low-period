---
title: "OpenClaw 安全配置应通过 AGENTS.md 显式限定文件系统范围"
platform: "claude"
source_conversation: "10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d.md"
source_note: "[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]"
source_range: "lines 451-646"
tags:
  - ai-chat
  - ai-agent
  - security-config
  - openclaw
---

# OpenClaw 安全配置应通过 AGENTS.md 显式限定文件系统范围

最有效防护是在 AGENTS.md 中明确定义读写路径白名单，例如仅允许读写 /home/agent/workspace/，禁止访问 /home/、/etc/、/var/，并禁止删除 7 天以上文件而不经确认。生产环境应将 exec.security 设为 allowlist，仅放行必要命令。

- 依据：Medium 文章（Capodieci）引用 CLTR 700 起事件分析，明确给出 AGENTS.md 文件系统范围配置和 exec.security allowlist 示例。
- 来源：[[10-思考/AI对话归档/10-对话/Claude/Hermes与OpenClaw的对比__2d64f972-d|Hermes与OpenClaw的对比__2d64f972-d]]
