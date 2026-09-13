# ccset Wiki

**ccset**（npm 包名 `@droite/ccset`）是一个终端 UI（TUI）工具，用正确的方式生成和编辑编码代理（Coding Agent）的配置文件。

把编码代理指向第三方 API 服务，通常意味着手工编辑一堆字段名没有统一文档的 JSON 文件；一个拼写错误就会产生一份“看起来是对的”却静默失败的配置。ccset 负责生成和编辑这些文件，并展示磁盘上已有的内容。

```
npx @droite/ccset
```

支持三个编码代理：Claude Code、opencode 和 Codex CLI。

> **ccset 只生成配置，不负责激活配置。** 对 Claude Code 而言，激活就是运行 `claude --settings <路径>`，ccset 在每次成功写入后原样打印这条命令；opencode 和 Codex 在启动时读取配置，没有需要激活的东西，ccset 会如实说明，而不是编造一条命令。

## 基本信息

| 项目 | 内容 |
| --- | --- |
| 运行方式 | `npx @droite/ccset`（无需安装），或全局安装后使用 `ccset` |
| 运行环境 | Node.js 18 及以上 |
| 平台 | macOS、Linux 为受支持平台；Windows 为尽力而为（best-effort） |
| 许可证 | MIT |
| 交互模式 | 默认交互式 TUI；非 TTY 环境下打印说明并以退出码 2 退出。`ccset --agent <id> <command>` 提供非交互命令（默认一行式报告，`--json` 输出 JSON 信封） |

## Wiki 目录

### 用户篇

- [项目概述](https://github.com/Right202209/ccset/wiki/项目概述)：ccset 解决什么问题，产品定位，设计目标，治理与支持边界
- [安装与快速开始](https://github.com/Right202209/ccset/wiki/安装与快速开始)：运行方式、命令行、非交互命令、环境变量、退出码、按键操作
- [功能一览](https://github.com/Right202209/ccset/wiki/功能一览)：三个代理各自的菜单功能、非交互命令、触碰的文件、特殊行为与限制

### 架构篇

- [架构总览](https://github.com/Right202209/ccset/wiki/架构总览)：三层架构与命令缝隙、`types.ts` 数据契约、静态注册表、编解码器（Codec）缝隙、ADR 决策记录
- [核心模块（src/core）](https://github.com/Right202209/ccset/wiki/核心模块)：原子写入、清单合并、备份、掩码、校验、错误分类等与代理无关的安全基础设施
- [TOML 编解码器](https://github.com/Right202209/ccset/wiki/TOML-编解码器)：面向 Codex `config.toml` 的保格式原位编辑器（`src/core/toml/`）
- [Agent 集成](https://github.com/Right202209/ccset/wiki/Agent-集成)：Claude Code、opencode、Codex CLI 三个集成模块的文件布局、托管键与加载保证
- [用户界面层（src/ui）](https://github.com/Right202209/ccset/wiki/用户界面层)：导航栈、五种屏幕视图、视口窗口化、终端能力（字形与折叠）
- [国际化（src/i18n）](https://github.com/Right202209/ccset/wiki/国际化)：`t()` 机制、代理字符串随模块分发、zh-Hans 目录、键回退链

### 安全篇

- [安全模型](https://github.com/Right202209/ccset/wiki/安全模型)：令牌掩码、0600 权限、原子写、备份中残留的旧令牌、测试连接的选择性发送
- [数据安全不变量与错误处理](https://github.com/Right202209/ccset/wiki/数据安全不变量与错误处理)：八条不可破坏的产品保证、错误分类、退出码、界面内错误恢复

### 开发者篇

- [开发与验证](https://github.com/Right202209/ccset/wiki/开发与验证)：构建命令、全部 `verify:*` 验证夹具与 `npm test` 串行链、代码质量门、CI 矩阵、文档地图
- [添加新 Agent 指南](https://github.com/Right202209/ccset/wiki/添加新-Agent-指南)：扩展边界（模块 + 注册表条目）、模块布局、易错点、验证夹具要求；配套的编码助手工作流程见仓库 `docs/agents/add-agent-workflow.md`
- [术语表](https://github.com/Right202209/ccset/wiki/术语表)：Screen / Frame / Agent / Provider / Managed key 等项目词汇及其禁用同义词

## 相关文档（仓库内）

| 文档 | 作用 |
| --- | --- |
| `AGENTS.md` | 贡献者与编码助手的共享工作流（`CLAUDE.md` 指向它） |
| `README.md` / `README.zh-CN.md` | 面向用户的行为说明 |
| `PRD.md` | 产品需求规格说明书，代码注释按节引用（如 `PRD 4.3`） |
| `Important Documentation.md` | 验证登记簿：所有需要实际运行才能确认的检查及其结果 |
| `CONTEXT.md` | 术语表（本 Wiki [术语表](https://github.com/Right202209/ccset/wiki/术语表)页的中文对照基础） |
| `docs/architecture.md` / `docs/verification.md` | 运行时边界与理由；按变更范围选择验证检查的指南 |
| `docs/adr/` | 已接受的架构决策记录 |
| `docs/adding-an-agent.md` / `docs/agents/add-agent-workflow.md` | 添加新 Agent 的完整指南与编码助手工作流程 |
| `CONTRIBUTING.md` / `SUPPORT.md` / `SECURITY.md` | 贡献、支持与安全政策 |
