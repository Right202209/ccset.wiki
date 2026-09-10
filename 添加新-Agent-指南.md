# 添加新 Agent 指南

本指南从“添加第二个”的经验写就，并随第三个更新：opencode 用了 `src/agents/opencode/` 下九个文件 + `src/registry.ts` 一行 + 一个验证夹具；Codex 用了十个文件和同样的一行，但还需要一个新编解码器；那是另一种改动，见文末。

动手前先读 [CONTEXT.md](https://github.com/Right202209/ccset/blob/master/CONTEXT.md) 的词汇（Screen、Frame、Agent、Provider）与 [CONTRIBUTING.md](https://github.com/Right202209/ccset/blob/master/CONTRIBUTING.md) 的验收门槛。完整英文原文见 [docs/adding-an-agent.md](https://github.com/Right202209/ccset/blob/master/docs/adding-an-agent.md)。

## 你实际在构建什么

一个代理模块把磁盘文件变成 `src/types.ts` 的五种 `ActionResult`（`form`、`list`、`status`、`confirm`、`message`），把提交的表单变回 `ManagedWrite[]`。它绝不 import `src/ui/`：若你发现自己想这么做，说明 `types.ts` 缺一种形状，那才是该提议的改动。

## 两文件规则

PRD §2.2 准则 5：添加一个 Agent 恰好触碰两个文件，即你的模块和 `src/registry.ts`。这是可强制执行的约束。若你需要改 `src/` 下其他任何东西，必是以下之一：

- 你需要一个字符串 → 放进自己的 `messages.ts`，不要进 `src/i18n/en.ts`。
- 你需要一个路径助手 → 放进自己模块的 `paths.ts`。`src/core/paths.ts` 只有 `resolveHome`、`backupsDirFor`、`listNamedFiles`（命名规则作为回调传入）。
- 你需要 core 差一点就能做的事 → 先把 core 改动作为独立 issue 提出（如 #33 之于 #34），不要夹带进代理 PR。

## 布局

九个文件，没有一个超过 300 行。`manifest.ts` 和 `providers.ts` 是会长大的两个；谁过了 300 行，通常是逻辑漏进了 manifest。

| 文件 | 内容 |
| --- | --- |
| `index.ts` | `Agent` 对象：`id`、`name`、`messages`、`detect`、`getActions` |
| `manifest.ts` | 纯数据。每个托管键只在此声明一次 |
| `constants.ts` | 模板默认值、枚举值、线上细节 |
| `paths.ts` | 配置在哪、备份去哪 |
| `global.ts` | 顶层配置的 `seed*` / `emit*` / `save*` |
| `providers.ts` | 同上，针对 Provider，外加发现逻辑 |
| `status.ts` | 只读视图。读一切，什么都不写 |
| `actions.ts` | 组装菜单动作 |
| `messages.ts` | 你的字符串，按代理 id 命名空间 |

若你的代理把凭据存在配置文档之外（如 Codex），再加 `auth.ts`（侧车）与 `activate.ts`（切换）；凭据在设置文件里就不需要这两个。

## 最容易做错的部分

### 删除不是优化

`value: undefined` 的 `ManagedWrite` 意为删除该键。关掉一个设置必须移除它，而不是写 `""` 或 `null`：否则 ccset 报告保存成功而旧值仍在文件里。每条“空白即省略”路径都走 `src/core/values.ts` 的 `textOrUndefined`、`intOrUndefined`、`csvOrUndefined`。

### 写入前立即重读

代理会在 ccset 打开期间重写自己的配置。`save*` 在保存内部重读目标，而不是用屏幕打开时的解析：那个陈旧解析会覆盖期间写入的内容。

### 绝不整体写子树

写叶子，不写父对象：

```ts
// 错:摧毁 options.headers 以及用户放进去的其他一切
{ path: ['provider', id, 'options'], value: { baseURL, apiKey } }

// 对:两个叶子,未托管兄弟键全部存活
{ path: ['provider', id, 'options', 'baseURL'], value: baseURL }
{ path: ['provider', id, 'options', 'apiKey'],   value: apiKey }
```

用户同样会编辑的映射也一样：opencode 的 `provider.<id>.models` 按键合并（磁盘上已有的 id 不动、新的加为 `{}`、列表里删掉的删除），整体写回会丢弃每模型设置。这需要当前磁盘状态，所以 `emitProvider` 把基座当参数，全仓库唯一这么做的 emit。

### 备份属于你

`backupFile(dir, path)` 的目录由你传入：`backupsDirFor(你的配置目录)`。这样你的轮换不会逐出别的代理的备份，ccset 也绝不会写进目标代理按自己的日程裁剪的目录。

### 字符串随模块分发

```ts
export const yourMessages: Record<string, Record<string, string>> = {
  en: { 'yourAgent.field.apiKey': 'API key' },
  'zh-Hans': { 'yourAgent.field.apiKey': 'API 密钥' },
}
```

每个键用你的代理 id 做命名空间。注册表合并时遇重复键抛错，你不可能静默重定义 shell 字符串。复用 `src/i18n/en.ts` 的共享词汇（`field.baseUrl`、`action.status`、各 `write.*`、`confirm.*`）而不是重述。两个为消除歧义而存在的字段：

- `Action.detailKey`：两个代理都叫“全局设置”却描述不同文件；
- `WriteReport.activateKey`：Claude Code 需要 `claude --settings <路径>`，opencode 启动即读、无物可激活。

### 说清楚你做不到的事

opencode 还会加载 JSONC 配置，而 ccset 无法让注释在 `JSON.parse` 往返中存活。于是 Status 报告该文件并警告，而不是照写不误或假装没看见。未知事项属于 `Important Documentation.md` §1，按 U1–U5 的方式处理，不要在代码里糊弄过去。

## 注册

```ts
export const AGENTS: Agent[] = [claudeCode, opencode, yourAgent]
```

注册表的全部改动就这一行。没有动态 `import()`、没有扫描：发布产物是 bundle，bundler 解析不了扫描路径。第二个代理注册后，代理选择屏开始出现（PRD §4.1），`--agent <id>` 获得第二个合法值；两者此前都是死代码，且都有夹具需要更新。

## 证明它

新代理需要 `scripts/` 里自己的门，按既有方式接进 `package.json`，对着 `mkdtemp` 家目录跑。至少覆盖：

- 保存后未托管键存活，包括托管键在你配置嵌套最深处的兄弟键；
- 空白字段整体省略，没有 `null`、没有 `""`；
- 关掉托管选择即删除该键；
- 秘密在 Status 中掩码，绝不完整出现；
- 备份轮换到 `MAX_BACKUPS` 且 POSIX 上 0600。

然后变异你自己的代码，确认门会变红。`verify:opencode` 曾对四个故意埋下的 bug 运行（整体写 models、跳过删除、空白写成 `""`、整体替换 `options` 子树），每个都红了。从未失败过的数据安全门等于没测过。

再走查你的每一屏，确认每条字符串都解析了。`t()` 未命中返回键本身，`messages.ts` 里的拼写错误会直接画给用户而不是抛错。`verify-codex-auth.ts` 有现成的走查：运行每个动作、下钻列表项（只 `run()`，永不 `confirm()`/`submit()`，那些是写入），断言绘制的字符串不是未解析键，且每个 `labelKey`、`helpKey`、`detailKey`、选项标签都存在。夹具里要 import `src/registry.js`：`registerMessages` 是该模块的加载时副作用，缺了它你的整个目录都显示缺失。

最后把实际运行的东西记进 [Important Documentation.md](https://github.com/Right202209/ccset/blob/master/Important%20Documentation.md)：本地构建通过不是平台门的证据。

## 若你的代理配置不是 JSON

这属于核心改动，不受两文件规则约束。在 PR 里如实说明，不要冒领准则 5。

`ConfigFile` 携带 `codec`，`src/core/config-file.ts` 按它分派。添加一个意味着：

- 一个读取器，产出 `JsonObject`，让代理与 Status 永远不认识格式；
- 一个独立于读取器的严格检查器，决定 ccset 是否被允许改写该文件；不过关的文件走与畸形 JSON 相同的“备份后重新开始”确认；
- 一个应用 `ManagedWrite[]` 的写入器。

保证活在写入器里：凡解析会丢弃的东西（注释、空行、键序、对齐），重建文档就会删掉，“未托管键存活”第一次保存就是假的。`src/core/toml/` 不重建：它记录每个值在哪，按区段拼接，没写的每个字节原样通过。先写一个“空写入列表下逐字节不变”的语料往返测试，再写其他任何东西。

`ConfigParseError` 是保存流程捕获的基类；为你的格式派生子类并带上自己的 `messageKey`/`titleKey`，让用户被告知文件没能成为哪种格式，而不是把 TOML 说成坏 JSON。

详细机制见 [TOML 编解码器](TOML-编解码器.md)。

相关页面：[架构总览](架构总览.md) · [Agent 集成](Agent-集成.md) · [开发与验证](开发与验证.md)
