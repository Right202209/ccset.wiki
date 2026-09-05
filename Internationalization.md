# 国际化（src/i18n）

## 基本机制

- 每条用户可见字符串都经 `t(key, params?)` 解析；参数用 `{name}` 占位符。
- 目录：`src/i18n/en.ts`(shell 词汇——**其中不出现任何代理名**)+ 每个代理自己的 `messages.ts`，由注册表按代理 id 命名空间合并。
- 语言选择是**显式选择加入**:`CCSET_LOCALE=zh-Hans` 选中简体中文目录；未设置或任何其他值都是英文。ccset **从不探测**系统区域设置——想要中文的人会自己说。
- locale 归一化宽容书写差异：大小写、`_`/`-`、尾码与修饰符都被折平（`ZH_hans.UTF-8` ≡ `zh-Hans`）；但脚本标签本身必须精确——`zh-TW`、`zh-CN` 不命中任何目录，因为把地区标签猜成脚本目录正是错误语言上线的方式。

## `t()` 的回退链与降级

```
活动 locale 目录 → 英文目录 → 键本身
```

- 键缺失**不抛错**，返回键本身：标签里的拼写错误退化为可见字面量（`field.model`），而不是崩溃——两个夹具正是靠这个行为抓住了 #33 的重命名。
- 代理尚未翻译的键显示英文；只有**任何**目录都没有的键才显示键本身。
- 注意：大量键是**间接引用**的（`FieldSpec.labelKey`/`helpKey`、`Action.detailKey`、`WriteReport.activateKey`、校验器返回值、`CcsetError.messageKey`、模板拼出的家族如 `prompt.${kind}Line`），对 `t('…')` 做机械 grep 会漏报使用量。

## registerMessages —— 代理字符串随模块分发

```ts
export const claudeCodeMessages: Messages = {
  en:      { 'claudeCode.field.proxyEnabled': 'Proxy', ... },
  'zh-Hans': { 'claudeCode.field.proxyEnabled': '代理', ... },
}
```

这是 PRD §2.2 准则 5(“添加代理恰好两个文件”)成立的前提：没有它，任何要给屏幕命名的代理都不得不改 `src/i18n/en.ts`，第三个文件就回来了。规则：

- 条目合并进**声明它的那个 locale** 的目录；某 locale 还没翻译某代理，就回退英文。
- 键以代理 id 命名空间，两个代理不可能相撞。
- 与既有键重复 → **抛错**，宁可启动失败也不静默改写 shell 已在使用的文本。
- shell 未携带的 locale → **抛错**，否则条目会无痕迹地被丢弃。

## zh-Hans 目录

- `src/i18n/zh-Hans.ts` 是 PRD 规划的“纯增量的第二个目录”；代理的中文条目放在各自 `messages.ts` 的 `'zh-Hans'` 块中。
- `verify:i18n-zh` 门：**每个代理的两套目录逐键一致**——缺块或缺键都会变红；未翻译的代理是红色的门，不是静默的缺口（该夹具会先 `npm run build`，验证的是发布产物）。
- `CCSET_ASCII=1` 时：装饰/帮助/正文的非 ASCII 标点与掩码符号由 `terminal.ts` 的 `fold()` 折叠为可打印 ASCII;**中文文本不被转写**——七位终端本就画不出中文，转写是伪装。

## 添加第三种语言

一个新文件加 `index.ts` 里的一行（目录表），再给每个代理的 `messages.ts` 添一个对应 locale 的块。运行时未翻译的键回退英文，但 `verify:i18n-zh` 的逐键一致要求会立刻点名缺失的部分。

相关页面：[UI 层](UI-Layer.md) · [Agent 集成](Agent-Integrations.md) · [安装与快速开始（环境变量）](Getting-Started.md)
