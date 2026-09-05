# 安全模型

ccset 经手的是 API 令牌。以下每一条都是产品保证，破坏任何一条都是**发布阻塞项**，不是普通 bug。

## 令牌掩码

- 规则：显示前 4 与后 4 个字符，中间是**固定宽度**的 `•` 串（`MASK_MIDDLE_WIDTH = 8`）——掩码不编码真实长度；长度 ≤ 8 的密钥整体掩码。
- 适用范围：输入、Status、审查屏、错误消息，**一视同仁**。秘密字段由 `manifest.ts` 的 `SECRET_FIELD_IDS` 统一声明。
- 实现保证：`errors.ts` 的 `wrapFsError` **丢弃 OS 错误文本**再翻译进错误分类——OS 消息可能嵌入路径，把它挡在 UI 外，也让“令牌绝不出现在错误消息里”的规则保持简单。忙碌标签（`busyLabel`）被要求无密文描述。
- 令牌也绝不出现在日志、堆栈跟踪或进程参数中。

## 文件权限

- ccset 写出的每个可能含凭据的文件在 POSIX 上为 **0600**;ccset 自有目录为 **0700**。`chmod` 在 `rename()` 之后、路径对用户可见之前立即执行。
- 备份同样 0600。
- **该保证仅限 POSIX。** Node 的 `fs.chmod` 在 win32 上只能切换只读位，NTFS ACL 不受影响；因此 chmod 失败在 win32 被吞掉而不是中断有效写入，README 把 0600 明确措辞为 POSIX-only。WSL 下写 Linux 文件系统适用该保证，写到挂载的 Windows 文件系统则不适用。

## 原子写

- 同目录临时文件 → 写入 → chmod → `rename()`;`rename()` 在 POSIX 上原子，崩溃中的保存只留下“完全旧”或“完全新”的目标。
- 备份复制同样先落临时名再 rename:`fs.copyFile` 不是原子的，崩溃中途的截断文件绝不能顶着正式备份名存在——备份是保存出错时唯一的原件。

## 备份会保留旧令牌（必须知道的后果）

- 每次写入前，目标先复制到 `<代理配置目录>/backups/ccset/`(Claude Code:`~/.claude/backups/ccset/`;opencode:`~/.config/opencode/backups/ccset/`;Codex:`~/.codex/backups/ccset/`)，每文件保留 10 份、最旧优先裁剪。
- 因此**轮换令牌后，旧令牌仍留在备份副本里**，直到你从该代理的 Status 屏运行 **Clear ccset backups**。删除 Codex Provider 的侧车凭据也不删它的备份，同理。
- **中断备份的残缺副本不会被藏起来**：它持有正在复制的凭据，Status 以警告列出，直到 Clear 清除。Clear 只删 ccset 创建的文件，目录内其他内容不动。

## 令牌离开你机器的唯一路径：测试连接

- 只在 Claude Code 模块提供，独立菜单动作，**从不**由保存触发、**绝不**自动执行。
- 发送前显示目标主机并请求确认——传输一个真实凭据必须是用户当场的明确选择。
- 单个最小请求，10 秒超时；**响应体被丢弃不读**(`response.body?.cancel()`)，因为它可能回显令牌或携带用户会截图的 Provider 侧细节。只有状态码离开函数。
- opencode 与 Codex **没有**测试连接：前者的线上协议取决于用户点名的 SDK 包，后者的端点说 Responses API 而 ccset 的探针是 Anthropic 形状的——发不出一个诚实的请求，就一个也不发。

## 其他防线

- **URL 协议白名单：** `validateBaseUrl` 只接受 `http:`/`https:`,`file:` 与 `javascript:` 的 URL 到不了 `fetch`。
- **文件名即攻击面：** Provider 名称按“将成为文件名”校验（字符集、路径分隔符、`.`/`..`、代理声明的保留名），`../` 之类的名字进不了文件系统。
- **畸形目标绝不静默覆盖：** 已存在但解析失败的文件会先询问“备份后重新开始？”，两条路径都先备份，决定权在用户。
- **`~/.claude.json` 与 `~/.codex/auth.json` 的只读/整替策略**见[数据安全不变量](Invariants-and-Errors.md)——避免与活跃写者竞态同样是凭据安全的一部分。

## 安全问题报告

见仓库根目录 [SECURITY.md](../SECURITY.md)；数据丢失或凭据暴露类缺陷按最高优先级处理（见 [SUPPORT.md](../SUPPORT.md)）。

相关页面：[核心模块](Core-Modules.md) · [数据安全不变量与错误处理](Invariants-and-Errors.md) · [功能一览](Features.md)
