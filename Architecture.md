# 架构总览

## 三层架构，一个数据契约

```
┌────────────────────────────────────────────────────────────┐
│ src/cli.tsx        参数解析、TTY 守卫、环境变量边界、挂载 Ink │
├────────────────────────────────────────────────────────────┤
│ src/ui/            导航栈 + 五种屏幕的渲染,不认识任何具体代理   │
├────────────────────────────────────────────────────────────┤
│ src/registry.ts    静态手写注册表:AGENTS = [claudeCode,      │
│                    opencode, codex],并合并各代理的字符串      │
├────────────────────────────────────────────────────────────┤
│ src/agents/<id>/   各代理集成:文件布局、托管键清单、seed/emit   │
├────────────────────────────────────────────────────────────┤
│ src/core/          与代理无关的安全基础设施:原子写、合并、备份、  │
│                    掩码、校验、错误分类、TOML 编解码器          │
└────────────────────────────────────────────────────────────┘
```

**`src/types.ts` 是缝隙（seam）。** 一个代理模块只返回 `ActionResult`——`form`、`list`、`status`、`confirm`、`message` 五种屏幕之一——UI 只渲染这五种形状。UI 不认识 Claude Code，代理也不认识 Ink。**添加代理意味着写一个产出这些屏幕的模块，而不意味着碰 `src/ui/`。**

接口围绕 `getActions()` 而非一次性 `promptForSettings()/applyConfig()` 成对签名，因为菜单有多个独立动作，一次性“提问后应用”的签名驱动不了它。

## 静态注册表

`src/registry.ts` 是手写静态数组：没有文件系统扫描、没有动态 `import()`——发布的产物是一个 bundle,bundler 无法解析扫描出来的路径，`npx` 消费者也不可能往 `src/` 里塞文件。

它还做一件加载时副作用的事：`registerMessages(agent.messages)` 把每个代理自己的字符串合并进 i18n 目录，遇**重复键直接抛错**而不是静默覆盖 shell 文本。任何想解析代理键的代码都必须 import 这个模块，否则整套 `codex.*` 键会退化成可见的字面量。

## 目录结构

```
src/
├── cli.tsx              # 入口:参数、TTY 守卫、CCSET_* 只在此读取
├── registry.ts          # 静态 AGENTS 数组 + 消息合并
├── types.ts             # 共享词汇:Agent、Action、五种 Screen、FieldSpec、ConfigFile
├── core/
│   ├── config-file.ts   # 编解码器缝隙:LoadedConfig 携带 raw + data
│   ├── json-file.ts     # 解析、原子写(temp + rename)、0600
│   ├── merge.ts         # 清单应用:设值 / 删除 / 其余原样保留
│   ├── backup.ts        # 时间戳备份、0600、按文件轮换裁剪
│   ├── copy.ts          # 原子字节复制(备份、凭据迁移)
│   ├── mask.ts          # 令牌掩码
│   ├── values.ts        # 表单↔JSON 强转("空白即省略"的实现处)
│   ├── save.ts          # runSave / successMessage,解析失败→确认屏
│   ├── validate.ts      # 校验器工厂(保留名单由代理提供)
│   ├── errors.ts        # CcsetError 分类,带 i18n 键与退出码
│   ├── paths.ts         # resolveHome / backupsDirFor / listNamedFiles
│   ├── constants.ts     # 全部具名常量(无魔数)
│   └── toml/            # 保格式 TOML 编解码器(见专页)
├── i18n/
│   ├── index.ts         # t()、locale 解析、registerMessages
│   ├── en.ts            # shell 词汇(不出现任何代理名)
│   └── zh-Hans.ts       # 简体中文目录
├── ui/
│   ├── App.tsx          # 根组件 + 头部导航路径 + 放弃修改询问
│   ├── useScreens.ts    # 导航栈(Frame[])
│   ├── Menu.tsx、Views.tsx、Field.tsx、ReviewForm.tsx、
│   ├── SelectList.tsx、Status.tsx、Viewport.tsx、
│   ├── useReviewForm.ts # 表单状态机(行、Advanced、校验、ctrl+s)
│   ├── terminal.ts      # 字形集、颜色集、busy 帧、fold()
│   └── keymap.ts        # 每种屏幕的按键绑定 + 自检
└── agents/
    ├── claude-code/     # 首个代理,参考实现
    ├── opencode/        # 第二个代理,单文档多 Provider
    └── codex/           # 第三个代理,首个非 JSON + 凭据侧车
```

每个文件保持在 300 行以内；`manifest.ts` 是纯数据，这正是 `actions.ts` 和 `ReviewForm.tsx` 能保持小巧的原因。

## 编解码器缝隙（Codec seam）

`ConfigFile` 携带 `codec: 'json' | 'toml'`，这个缝隙是**真实的而非名义上的**:

- `readConfigFile` 返回 `LoadedConfig`，同时携带 `data`(解析结果，供播种表单和 Status)与 `raw`(原文，供原位编辑的编解码器使用)。
- `writeConfigFile` 接收该基座加 `ManagedWrite[]`。
- `json` 从解析对象重建文档；`toml` 编辑原文——TOML 文档携带注释、空行与键序，重新序列化会删掉它们（ADR 0003）。
- 新增第三种格式意味着新增一个编解码器，而不是改造接口。

`ConfigParseError` 是保存流程捕获的基类，子类携带自己的 `messageKey`/`titleKey`，让 TOML 目标被描述为 TOML 而不是“坏 JSON”。退出码同为 `4`(`EXIT_INVALID_CONFIG`)。

## 关键设计决策（ADR）

| ADR | 决策 | 一句话理由 |
| --- | --- | --- |
| [0001](../docs/adr/0001-project-governance-and-support-boundaries.md) | 项目治理与支持边界 | 单维护者、尽力而为；完整 PR 即范围提案；macOS/Linux 受支持，WSL/Windows 尽力而为 |
| [0002](../docs/adr/0002-flow-scrolling-tui-with-windowed-regions.md) | TUI 保持流式滚动，只对长区域做窗口化 | 应用不独占终端；成功消息要留在终端自己的回滚区里供复制，固定高度重绘会毁掉这条轨迹 |
| [0003](../docs/adr/0003-edit-toml-in-place-rather-than-re-serialising.md) | TOML 原位编辑，而非重新序列化 | “未托管键逐字节存活”的保证对注释、空行、键序同样成立；扫描位置而非解析重排 |

## 添加代理的成本

PRD §2.2 准则 5:**添加一个 Agent 恰好触碰两个文件**——`src/agents/<id>/` 下的新模块与 `src/registry.ts` 的一行。这是可强制执行的且已被强制执行：加入 opencode 时，`src/` 下该目录之外只改了 `registry.ts` 一个文件（按 diff 验证）。曾经破坏它的是 `src/i18n/en.ts`(代理要给屏幕命名)，解法就是让 `Agent` 携带 `messages` 随模块分发。若代理的配置不是 JSON(如 Codex 的 TOML)，则是核心层改动，不受两文件规则约束——详见[添加新 Agent 指南](Adding-an-Agent.md)。

继续深入：[核心模块](Core-Modules.md) · [TOML 编解码器](TOML-Codec.md) · [Agent 集成](Agent-Integrations.md) · [UI 层](UI-Layer.md)
