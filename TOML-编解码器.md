# TOML 编解码器（src/core/toml）

Codex CLI 的 `~/.codex/config.toml` 是 ccset 写的第一个非 JSON 目标，PRD §4.3 预留的 `Codec` 缝隙在它之前都只是名义上的。

## 为什么必须原位编辑（ADR 0003）

TOML 携带三样 JSON 没有的东西：注释、空行、作者选择的键序与对齐。ccset 的常设保证是“每一个未托管键在保存后逐字节存活”，所以“解析成对象再打印回去”的编解码器在这里不可用：第一次保存就会静默删光用户手写的每一条注释。

- 设值替换该值占据的区段（span）；
- 加键在其所属的表中插入一行；
- 删键删除一行；
- 其余每个字节原样复制。往返保真由构造保证，不靠一个碰巧与作者一致的格式化器。

读取是独立且刻意有损的：offset date-time、`inf` 等没有 JSON 等价物，就按原文文本保留。ccset 不管理它们，写入器也绝不碰自己没写过的东西。

为什么不用 npm 包：当时唯一一个能保格式修补 TOML 的 JavaScript 包 2022 年后未再发布、周下载量只有几百，不足以承载“用户手写配置必存活”的保证。扫描器就是这个决定的代价，且规模有界：ccset 只写标量，写入器很小，扫描器由一批“空写入列表下必须逐字节不变”的语料夹具守护（`verify:codex` 对语料逐份做往返校验）。

## 六个文件

| 文件 | 职责 |
| --- | --- |
| `scan.ts` | 容错的扫描器：记录键、值、表头在原文中的位置（而非值本身） |
| `parse.ts` | 把文档读成 `JsonObject`（供播种表单与 Status） |
| `check.ts` | 严格的语法检查：决定 ccset 是否被允许改写这个文件 |
| `edit.ts` | 应用 `ManagedWrite[]`：按区段拼接，产出编辑后的完整文本 |
| `format.ts` / `strings.ts` | 渲染 ccset 写出的值（标量、字符串、布尔、数组的 TOML 形式） |

扫描器刻意宽容，检查器刻意严格：编辑动作绝不能拒绝运行；但一个未通过检查的文件会以确认屏（“备份后重新开始”）抵达用户面前，而不是被静默改写。这与 JSON 侧 `runSave` 捕获 `ConfigParseError` 后给出的确认流完全一致。`TomlParseError` 是 `ConfigParseError` 的子类，携带自己的 `messageKey`/`titleKey`，错误消息会说明“不是有效的 TOML”而不是“不是有效的 JSON”。

## 接入方式

`src/core/config-file.ts` 按 `ConfigFile.codec` 分派（`json` | `jsonc` | `toml`）：

- `readConfigFile`：JSON → `parseJsonObject`；TOML → `findTomlProblem`（严格检查，失败抛 `TomlParseError`）+ `readTomlObject`；JSONC → `jsonc-parser` 的语法树 + ccset 自家的严格检查。返回的 `LoadedConfig` 携带 `raw` 原文，这是它独立于 `json-file.ts` 存在的理由。
- `writeConfigFile`：TOML → `applyTomlWrites(base.raw, writes)`（编辑原文）；JSONC 同理用自家编辑器（ADR 0004：解析借 npm，编辑自研）；JSON → 从解析对象重建。产物统一经 `writeTextAtomic` 原子落盘（0600）。

## 对“添加代理”的意义

JSON、JSONC、TOML 三种编解码器已经就位，匹配目标格式时直接复用它们的读取器、严格检查器与编辑器。只有目标格式需要**新的**编解码器时，才属于核心层改动，不受“模块 + 注册表条目”边界约束。需要提供：读取器（产出 `JsonObject`，让代理与 Status 永远不认识格式）、独立于读取器的严格检查器、以及应用 `ManagedWrite[]` 的写入器。保证活在写入器里：凡解析会丢弃的东西（注释、空行、键序、对齐），重建文档就会删掉，“未托管键存活”第一次保存就会变假。动手前先用一份“空写入列表下逐字节不变”的语料证明往返保真，`docs/adding-an-agent.md` 末节即此指南。

相关页面：[核心模块](核心模块.md) · [Agent 集成 · Codex](Agent-集成.md#codex第三个代理首个非-json) · [数据安全不变量](数据安全不变量与错误处理.md)
