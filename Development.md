# 开发与验证

## 基本命令

```bash
npm install          # Node.js 18+
npm run typecheck    # tsc --noEmit,覆盖 src/、scripts/、tsup.config.ts
npm run build        # tsup -> dist/cli.js,单文件 ESM bundle + shebang
```

没有 lint 脚本，也没有单元测试框架。**测试套件就是 `scripts/` 里的可执行验证夹具**——每个用 tsup 打包进一次性的 `.verify/` 目录，运行一次，然后清理。“跑单个测试”的单位就是按名字跑一个 `verify:*`。

## 验证夹具（`npm run verify:*`）

| 命令 | 覆盖内容 | 先构建 dist? |
| --- | --- | --- |
| `verify:global-settings` | D1–D3、D8：未托管键存活、关代理即删除、重复保存幂等、备份内容与权限 | 否 |
| `verify:opencode` | O1–O7：四层深处的未托管兄弟键、空白即省略、未托管删除、`models` 按键合并、掩码、备份轮换、`.jsonc` 只报告不写入 | 否 |
| `verify:codex` | C1–C9 + TOML 编解码器 + 一次屏幕走查：13 份文档语料的往返保真、跨编辑的格式存活、凭据侧车、切换与采纳流、i18n 键全部可解析 | 否 |
| `verify:i18n-zh` | 每个代理的 en 与 zh-Hans 目录逐键一致；缺块或缺键变红 | **是** |
| `verify:provider-safety` | D7、D9：嵌套未托管 Provider 键、每文件 10 份备份裁剪、掩码、错误路径无令牌 | 否 |
| `verify:write-safety` | D4–D6、E3:`~/.claude.json` 不被改写、缺失时创建、保存中 SIGKILL、只读目标退出码 3 | 否 |
| `verify:ui-render` | 接口本身：`ink-testing-library` 渲染组件树，对两套字形各跑一遍完整场景；每个 ASCII Rendered 绘制帧断言掩码令牌、唯一焦点与可打印 ASCII；含代理选择屏与视口场景 | 否 |
| `verify:header-path` | 页眉导航路径：段随 push 累积、随 back 丢弃、超宽时从前面省略 | 否 |
| `verify:review-form` | 审查表单的行处理：焦点、变更标记、提示、Advanced 开关、`ctrl+s` | 否 |
| `verify:error-recovery` | 界面内错误恢复：错误屏堆叠、输入保留、可重试 | 否 |
| `verify:malformed-dirty` | T6、T9：畸形目标确认流与未保存修改询问，**经真实 PTY 驱动** | **是** |
| `verify:status-terminal` | Status 列表/刷新、窄终端布局、`--version` 与非 TTY 退出码 2 | **是** |
| `verify:release-artifact` | 打 tarball、装进临时项目、检查内容 / bin / shebang / 权限 | **是** |

- `npm test` 依序运行其中的 11 个（global-settings → opencode → codex → provider-safety → write-safety → ui-render → header-path → review-form → malformed-dirty → status-terminal → release-artifact）；`verify:i18n-zh` 与 `verify:error-recovery` 是独立门户，不串在 `npm test` 里。
- **helper 模块**(`scripts/ui-session.ts`、`ui-assertions.ts`、`verify-viewport.ts`、`kill-harness.ts`、`verify-toml-codec.ts`、`verify-codex-auth.ts`)不是门，是被上面的门导入的模块——拆开是为了每个文件不超过 300 行。
- `verify:write-safety` 是唯一**fork 自身**的门：bundle 经 `--kill-child` 重入，使 SIGKILL 下的子进程跑的就是发布的 `saveGlobal` 而非其复制品。它先对照一次不间断保存做校准，再断言 kill 落在 `rename()` **两侧**——机器过快或过慢都会响亮地失败，而不是空过。
- `verify:codex` 经**注册表**取字符串：`registerMessages` 是 `src/registry.ts` 的加载时副作用，跳过该 import 的夹具会让所有代理键显示未解析。

## 手动验证的约定

- `CCSET_HOME`(`core/paths.ts:resolveHome`)与 `CCSET_ASCII`(`ui/terminal.ts:resolveTerminal`)都只在 `cli.tsx` 边界读取。所有夹具把 CLI 指向 `mkdtemp` 目录；手动运行也请如此，**绝不写进真实的 `~/.claude`**。
- 直接挂载 `App` 的门绕过 `cli.tsx`：经 `ctx` 传入 scratch home、经 `terminal` 传字形集、需要测终端尺寸时经 `viewport` prop 钉死（替代读 stdout）。
- 交互式检查需要 PTY——管道 stdin 按设计退出码 2。

## 代码质量门（对每个被触碰的文件强制）

函数 ≤ 50 行；文件 ≤ 300 行；嵌套 ≤ 3 层；位置参数 ≤ 3；圈复杂度 ≤ 10;**无魔数**——具名常量进 `src/core/constants.ts`。

风格：无分号、单引号、两空格缩进；TypeScript 严格模式 + `noUncheckedIndexedAccess`(索引访问是 `T | undefined`，必须收窄)；模块解析 `Bundler` 但源码 import 仍带 `.js` 扩展名（`.ts` 文件里写 `'./paths.js'`）——照抄即可。

## CI(`.github/workflows/ci.yml`)

矩阵：**Ubuntu / macOS / Windows × Node 18 / 20 / 22**。每格执行：

1. `npm ci` → `npm run typecheck` → `npm run build`;
2. **运行时冒烟**(bash，三平台唯一共同 shell):`--version` 打印包版本且零 ANSI 转义字节；非 TTY stdin 退出码 2 且拒绝信息零 ANSI;
3. `npm pack --dry-run` 验证包内容；
4. **验证夹具**仅在非 Windows 跑（`npm test`）——Windows 的 PTY 桥不可用，故跳过。

冒烟只测非交互面；原生 Windows 的交互使用保持尽力而为。

## 文档地图

| 文档 | 作用 |
| --- | --- |
| [PRD.md](../PRD.md) | 规格说明。代码注释按节引用（`PRD 4.3`）；决策理由在那里时保持这种引用 |
| [Important Documentation.md](../Important%20Documentation.md) | 验证登记簿。每项运行时检查连同结果记录在案；§9 是只追加的历史。**记录你实际运行过的东西**：本地构建通过不是平台门的证据 |
| [CONTEXT.md](../CONTEXT.md) | 术语表。使用它的词（见本 Wiki [术语表](Glossary.md)），避开其 `_Avoid_` 列出的同义词 |
| [docs/adr/](../docs/adr) | 已接受的决策。改动某领域前先读覆盖它的 ADR；冲突要摆到台面，不要静默覆盖 |
| [README.md](../README.md) / [README.zh-CN.md](../README.zh-CN.md) | 面向用户的行为。行为变更更新英文文档；中文文档覆盖到该行为时同步更新 |

## 提交与 PR 约定

简洁的常规式主题：`feat:` / `fix:` / `docs:` + 祈使句描述；保持提交聚焦。PR 应说明用户可见的变更、列出验证命令与手动场景、链接相关 issue 或设计说明；改 TUI 时附终端截图。见 [CONTRIBUTING.md](../CONTRIBUTING.md)。

相关页面：[添加新 Agent 指南](Adding-an-Agent.md) · [架构总览](Architecture.md) · [项目概述](Overview.md)
