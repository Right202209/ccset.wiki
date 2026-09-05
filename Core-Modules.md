# 核心模块（src/core）

`src/core/` 与具体代理无关，是全部安全性质量的所在地。代理模块调用这些工具，却不重新实现它们。

## json-file.ts —— 原子写与 JSON 解析

- `readJsonFile`：文件不存在**不是错误**，返回 `{ exists: false, data: {} }` 的空配置。
- `parseJsonObject`:`JSON.parse` 失败时抛 `JsonParseError`，并把 V8 的 "position 42“ 尽力转成人话（”line 3, column 7"）。
- `writeTextAtomic`:**同目录临时文件 → 写入（mode 0600）→ chmod → rename()**。`rename()` 在 POSIX 上原子，崩溃中的写入只会留下“完全旧”或“完全新”的目标。接收的是**文本**而非对象，因为保格式编解码器产出的是原文的编辑副本，不是解析结果的再序列化（ADR 0003）。
- `chmodBestEffort`:win32 上 chmod 只能切换只读位，失败被吞掉——POSIX-only 的 `0600` 保证正是这样措辞的。
- `readMode` / `fileExists` / `ensureDir`(目录 0700)。

## merge.ts —— 清单合并语义

```ts
interface ManagedWrite {
  path: string[]                  // 托管键的 JSON 路径
  value: JsonValue | undefined    // undefined 意为“删除该键”
}
```

- `applyManagedWrites(base, writes)`：对解析后的对象深拷贝后逐条应用；**其他一切键在任意嵌套层级原样通过**。
- `setPath` 只写叶子，从不写父对象——托管路径上不是对象的中间层可以被替换（它在托管路径上），未托管的兄弟键不受影响。
- `deletePath` 在真正发生删除的路径上顺带移除被清空的中间对象；用户手写的 `env: {}` 不会被碰。
- `value: undefined` 表示删除是**正确性要求而非优化**：没有它，回答“关闭代理”后 `HTTPS_PROXY` 仍留在文件里，ccset 却报告成功。
- `countUnmanagedKeys`：按叶子计数未托管键，供 Status 报告“保留了什么”。

## backup.ts —— 备份

- 位置由调用方传入：`backupsDirFor(配置目录)` = `<配置目录>/backups/ccset/`——ccset 自有的子目录，刻意**不**放进代理自己会裁剪的目录（如 `~/.claude/backups/`，其裁剪规则未知）。
- `backupFile(dir, path)`：先复制到临时名（`.ccset-partial.<basename>.<pid>`）再 rename 成 `<basename>.backup.<epoch毫秒>`，因为 `fs.copyFile` 不是原子的——崩溃中途的截断文件绝不能顶着正式备份名存在。备份是保存出错时唯一的原件，静默截断是这整个模块要避免的失败。
- 命名冲突用毫秒时间戳加 `-N` 后缀解决；同一毫秒内的两次写入不会互相覆盖。
- **按配置文件**轮换：`MAX_BACKUPS = 10`，最旧优先裁剪——用 `settings.json` 的写入填满配额不会挤掉某个 Provider 文件的唯一备份。
- `backupStatusSection`：每个代理的 Status 共用的只读备份小节；**中断备份留下的残缺副本会被点名警告**(它持有正在复制的凭据，藏起来就是报告失败)，由 **Clear ccset backups** 清除。
- `clearBackups(dir)` 只删除 ccset 创建的文件（正式备份 + 残缺副本），目录里其他东西一概不动。

## copy.ts —— 原子字节复制

`copyFileAtomic`：同样走临时文件 + rename。用于备份，也用于搬移 ccset 并不建模的凭据（Codex 的 `auth.json` 整体替换与“采纳为档案”都是字节复制，OAuth 令牌块原样存活）。

## mask.ts —— 掩码

`maskSecret`：显示前 4 与后 4 个字符，中间替换为**固定宽度**(8 个 `•`)的掩码串——掩码不编码真实长度；短于等于 8 字符的密钥整体掩码（9 字符令牌露出 4+4 几乎等于全露）。适用于 Status、审查屏、日志与错误消息。

## values.ts —— 表单↔JSON 强转

- `textOrUndefined` / `intOrUndefined` / `csvOrUndefined`:**“空白即省略”的实现处**——空字段产出 `undefined`，最终不写 `null`、不写 `""`。
- `jsonToText`:JSON → 表单文本，数组渲染为逗号分隔列表。
- `withDefaults`：仅在种子无值处填模板默认值。

## save.ts —— 保存流程

`runSave(titleKey, save, busyLabel)`:

1. 先正常保存（`save(false)`）；
2. 若捕获到 `ConfigParseError`(目标文件此刻解析失败),**不崩溃也不覆盖**，转为一个确认屏：“备份并重新开始？”——措辞由错误自带，因此 TOML 目标会被描述为 TOML;
3. 成功时经 `successMessage` 渲染：写入路径、 resulting mode、备份路径（或“无备份”）、附加行，以及代理指定的激活命令行（`activateKey` 缺省为 `write.activate`）。

## validate.ts —— 校验器工厂

所有校验器返回**描述问题的 i18n 键**或 `null`:

- `makeFileNameValidator(reserved)`：名称将成为文件名——拒绝空、路径分隔符、`.`/`..`、字符集 `[A-Za-z0-9_-]+` 之外、保留名（保留名单由代理提供，`local`/`json` 是 Claude Code 的事）。
- `makeKeyNameValidator(reserved)`：名称将成为 JSON/TOML 键——路径分隔符无关紧要，字符集可由代理放宽。
- `validateBaseUrl`：仅接受 `http:`/`https:`——`file:` 或 `javascript:` 的 URL 绝不能到达 `fetch`。
- 其余：必填文本、可选正整数（上限 `CLEANUP_DAYS_MAX = 36500`）、自由文本、URL 拼接。

## errors.ts —— 错误分类与退出码

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `EXIT_OK` | 0 | 成功 |
| `EXIT_RUNTIME` | 1 | 运行时错误 |
| `EXIT_NOT_TTY` | 2 | 不是 TTY |
| `EXIT_PERMISSION` | 3 | 目标路径权限被拒 |
| `EXIT_INVALID_CONFIG` | 4 | 已有文件无法解析 |

- `CcsetError` 携带 `messageKey`(i18n 键)、`params` 与 `exitCode`，错误消息经 `t()` 翻译。
- `ConfigParseError` 携带 `titleKey` 与路径/位置参数；`JsonParseError` 与 `TomlParseError` 是其子类。
- `wrapFsError`：把文件系统错误翻译进分类，**OS 错误文本被丢弃**而不是转发——它可能嵌入路径，但把它挡在 UI 外也让“令牌绝不出现在错误消息里”这条规则保持简单。`EACCES`/`EPERM`/`EROFS` → `PermissionError`；其余 → `error.io`。
- `toCcsetError`：未知错误兜底为 `error.unexpected`，不携带原始消息。

## paths.ts —— 极薄的家目录层

第二个代理落地后，这里只剩三件与任何代理都相容的事：

- `resolveHome()`:`CCSET_HOME` 覆盖，否则 `os.homedir()`。
- `backupsDirFor(configDir)`：拼接 `backups/ccset`。
- `listNamedFiles(dir, nameOf)`：列目录并保留命名规则认可的条目——**命名规则是代理的回调**,ccset 对“什么算一个配置文件”没有意见；目录缺失不是错误，而是“尚未配置过的代理”。

## constants.ts —— 具名常量

`FILE_MODE = 0o600`、`DIR_MODE = 0o700`、`MAX_BACKUPS = 10`、`BACKUP_INFIX = '.backup.'`、`BACKUP_TEMP_PREFIX = '.ccset-partial.'`、`PROVIDER_NAME_PATTERN`、`MASK_VISIBLE_CHARS = 4`、`MASK_MIDDLE_WIDTH = 8`、`CONNECTION_TIMEOUT_MS = 10_000`、`ALLOWED_URL_PROTOCOLS` 等。全仓库无魔数。

相关页面：[TOML 编解码器](TOML-Codec.md) · [Agent 集成](Agent-Integrations.md) · [数据安全不变量](Invariants-and-Errors.md)
