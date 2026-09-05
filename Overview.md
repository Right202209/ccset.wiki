# 项目概述

## 背景与要解决的问题

开发者把 Claude Code 等编码代理连接到第三方 Anthropic 兼容 API 服务（路由器、代理、转售商）时，必须手工编辑 JSON 设置文件。这些字段的命名整体上没有文档、文件布局靠约定而非强制，一个拼写错误就会产生一份“看起来正确却静默失败”的配置。

ccset 是一个终端 UI，负责正确地写入这些文件，并把磁盘上已有的内容展示给你看。

## 产品定位

- **生成配置，不激活配置。** 对 Claude Code，激活是用户自己运行 `claude --settings <路径>`;ccset 的工作是让这条命令正确且可直接复制。opencode 和 Codex 在启动时读取配置，无需激活，ccset 也不会编造激活命令。
- **运行方式：** `npx @droite/ccset`，无安装步骤。
- **核心用户：** 为编码代理配置第三方 API 服务的个人开发者（不是企业管理员，也不是所有 Claude Code 用户）。
- **不做的事：** 诊断第三方服务的故障/计费/模型可用性、恢复丢失的令牌、为未验证平台及时修复。

## 设计目标（PRD §2.1）

1. 不手工编辑 JSON 即可配置 Claude Code 的全局设置和任意多个第三方 Provider 设置文件。
2. 绝不破坏用户已有的配置。
3. 通过 `npx` 运行，无安装步骤。
4. 保持“添加第二个 Agent”是两文件改动（见[添加新 Agent 指南](Adding-an-Agent.md)）。
5. 所有面向用户的字符串均可翻译，且不需要重写。

关键成功标准包括：从启动到写出全局配置的默认路径 **≤ 3 次交互**(菜单选择 → 审查表单 → 保存)；重跑 ccset 时保留 **每一个** 未托管键（按未托管子树字节比较验证）；ccset 写出的每个可能含凭据的文件在 POSIX 上权限为 `0600`。

## 非目标（v1）

- 激活 Provider(不改 shell rc、不把 Provider 文件复制成 `settings.json`、不做启动器)。
- 在 `~/.claude.json` 已存在时写入它（见[数据安全不变量](Invariants-and-Errors.md)）。
- 非交互 / 标志驱动的配置（Milestone 3，且届时令牌绝不能作为命令行标志出现）。
- 管理设置文件之外的密钥（keychain、`pass`、`apiKeyHelper`——仍被未知项 U1 阻塞）。
- 校验模型名在某个 Provider 上是否存在。

## 支持的代理

| 代理 | 配置格式 | 配置文件 |
| --- | --- | --- |
| Claude Code | JSON | `~/.claude/settings.json`、`~/.claude/settings.<名称>.json` |
| opencode | JSON | `~/.config/opencode/opencode.json` |
| Codex CLI | TOML | `~/.codex/config.toml`(凭据在 `~/.codex/auth.json` 与 `auth.<id>.json`) |

## 治理与支持边界（ADR 0001）

- ccset 是**单维护者、尽力而为**的开源项目，没有响应、修复、发布或长期版本支持承诺；只支持 npm 上的最新版本。
- 贡献者可以通过完整的 Pull Request 提出范围变更（PR 本身就是提案，不预设会被接受）；最终合并权与 npm 发布权归维护者。
- **受支持平台：** macOS、Linux。**尽力而为平台：** WSL、Windows Terminal + PowerShell(`cmd.exe`、移动终端不在范围内)。
- 涉及数据丢失、凭据暴露、无法启动或强制性发布检查失败的缺陷是**发布阻塞项**，无论排期如何都不得发布。
- 无法持续验证的集成可标记为**实验性**，可能被修改、降级或移除。

## 里程碑状态

- **Milestone 1(可发布的 MVP)** —— 功能代码完成；剩余工作是 `Important Documentation.md` §9.8 中的外部验证门（U1–U5、macOS、Windows）与 npm 发布本身。
- **Milestone 2(加固与可扩展性证明)** —— 基本完成：第二个代理（opencode）、使“两文件规则”严格成立的缝隙重构、`docs/adding-an-agent.md`、第三个代理（Codex CLI）及其 TOML 编解码器、zh-Hans 目录、错误恢复打磨。仍未构建且**刻意不做桩**的：`apiKeyHelper` 支持（被 U1 阻塞）、Codex Provider 路径的实测验证（U8/U9）。
- **Milestone 3(延伸)** —— 非交互模式、Windows/WSL 验证补强、更多语言目录。均未开始。

详见 [PRD.md](../PRD.md) 与 [Important Documentation.md](../Important%20Documentation.md)。

## 下一步阅读

- 想直接上手：[安装与快速开始](Getting-Started.md)
- 想了解每个菜单项做什么：[功能一览](Features.md)
- 想理解代码组织：[架构总览](Architecture.md)
