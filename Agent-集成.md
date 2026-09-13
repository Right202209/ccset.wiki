# Agent 集成（src/agents/）

每个代理是一个目录下的模块，实现 `src/types.ts` 中的 `Agent` 接口，把磁盘文件变成五种 `ActionResult` 屏幕，再把提交的表单变回 `ManagedWrite[]`。代理模块永不 import `src/ui/`：若你发现自己想这么做，说明 `types.ts` 缺一种形状，那才是该提议的改动。

```ts
interface Agent {
  id: string                    // 'claude-code' 等,kebab-case
  name: string                  // 菜单显示名
  messages?: Messages           // 仅本代理使用的字符串,按 locale 分组、按 id 加命名空间
  detect(ctx: Ctx): Promise<boolean>
  getActions(): Action[]
  commands?: AgentCommands      // 非交互命令面;缺省即只服务 TUI
}
```

通用文件形态（完整指南见[添加新 Agent](添加新-Agent-指南.md)）：`index.ts`（Agent 对象）、`manifest.ts`（纯数据，全部托管键声明一次）、`constants.ts`、`paths.ts`、`global.ts` / `providers.ts`（`seed*` 磁盘→表单、`emit*` 表单→写入、`save*`）、`status.ts`（只读）、`actions.ts`（组装菜单）、`messages.ts`（字符串）；提供非交互命令的代理再加 `commands.ts`（命令声明与处理器）与 `status-dto.ts`（无凭据的结构化状态数据，供命令呈现复用读取）。

检测一律只看文件系统：shell 出去跑 `claude --version` 之类是跨平台隐患，而且 ccset 应该能在代理从未运行过时就配置它；目录不存在也不是隐藏菜单的理由。

## claude-code：首个代理，参考实现

文件布局：

| 文件 | 内容 |
| --- | --- |
| `manifest.ts` | 纯数据：全局 8 个托管键 + Provider 8 个字段；表单与写入器都由它驱动。Claude Code 改设置结构时，爆炸半径就是这个文件 |
| `global.ts` / `providers.ts` | `seed*` / `emit*` / `save*`；`value: undefined` 的写入即删除 |
| `state.ts` | 专属 `~/.claude.json`：`inspectState` 只读；`createStateIfMissing` 仅在缺失时写 `{"hasCompletedOnboarding": true}`；任何代码都不更新它 |
| `save.ts` | 包装保存，使 `JsonParseError` 变成确认屏而非崩溃 |
| `actions.ts` | 四个菜单动作：全局设置 / Provider / 状态 / 测试连接 |
| `status.ts` | 只读视图：状态文件、每个 Provider（掩码令牌 + 可复制的 `claude --settings <绝对路径>`）、未托管键计数、备份小节 |
| `test-connection.ts` | 唯一的出站网络路径（opt-in，响应体丢弃不读） |
| `commands.ts` / `provider-commands.ts` | 非交互命令：`status` / `global set` / `provider set` / `state init` 的声明与处理器 |
| `status-dto.ts` / `status-present.ts` | 无凭据的结构化状态数据与命令呈现，读路径与 TUI Status 共享 |
| `paths.ts` / `constants.ts` / `messages.ts` | 一切 Claude Code 专属的东西（曾经放在 core/ 和 i18n/ 里的） |

Provider 发现：`~/.claude/` 下除 `settings.json` 外的每个 `settings.<名>.json` 都是 Provider 文件。文件系统是唯一的注册表，没有 ccset 自有的索引文件（索引会对非 ccset 创建的文件显示零 Provider，且手工一编辑就漂移）。解析失败的单个文件以错误条目列出，绝不阻止整屏渲染。

激活命令：`claude --settings <绝对路径>`，每次成功写入后打印。

## opencode：第二个代理，单文档多 Provider

结构性差异：opencode 把所有 Provider 放在同一份文档（`~/.config/opencode/opencode.json`）的 `provider` 键下，而 Claude Code 是一个 Provider 一个文件。因此：

- Provider 发现 = 对象键而非 glob；
- `ProviderList` 携带解析失败（畸形文件是“没有 Provider”，而不是“一个坏 Provider”）；
- `applyManagedWrites` 必须在 `provider.<id>.options.*` 四层深处保住未托管兄弟键。

三件承重的事：

1. `provider.<id>.models` 按键合并。磁盘上已有的模型 id 原样保留、新 id 添加为 `{}`、列表中删掉的 id 删除；整体写回会丢弃每模型的独立设置。这需要当前磁盘状态，`emitProvider(values, base)` 是全仓库唯一带基座参数的 emit。
2. `autoupdate` 写成真 JSON 布尔。表单领域是字符串，`"false"` 会读成真值。
3. 已存在的 `opencode.jsonc` 是托管目标，由保格式的 JSONC 编解码器原位编辑（ADR 0004：npm `jsonc-parser` 管语法与 span，编辑器自研）；此时旧的 `.json` 原样不动，ccset 也不创建 `.jsonc`。目标选择在 `paths.ts` 的 `opencodeTarget`。两个文件并存时 opencode 实际读哪个仍是未验证项 U6，弄清之前不要依赖写入结果。

非交互命令：`status` / `global set` / `provider set`（补丁语义，省略保留、`--unset` 显式删除）。

全局托管键：`model`、`small_model`、`share`、`autoupdate`、`username`、`disabled_providers`。Provider 块托管键：`name`、`npm`、`options.baseURL`、`options.apiKey`、`options.timeout`、`models`。

没有测试连接：自定义 Provider 的线上协议取决于用户点名的 SDK 包，不存在可诚实探测的单一端点。也没有要激活的东西：配置在每次 `opencode` 启动时读取，`WriteReport.activateKey` 由此而生。

## codex：第三个代理，首个非 JSON

三件从文件布局猜不出来的承重设计：

1. API key 不进 `config.toml`，因为 Codex 不在那里读它。Codex 解析 Provider 凭据的顺序是 `env_key`（环境变量名）→ `experimental_bearer_token` → 环境的 `auth.json`，且只有块上带 `requires_openai_auth = true` 时才走最后一条。ccset 走第三条：`auth.ts` 在 `~/.codex/auth.<id>.json` 侧车保存每个 Provider 的凭据，`providers.ts` 每次保存都从常量重新写上 `requires_openai_auth = true`（不信任磁盘现状）。丢掉它，块会写成功然后认证失败。
2. `auth.json` 被替换，从不被编辑。Codex 在登录与令牌刷新时重写它，与 `~/.claude.json` create-only 同理。`activate.ts` 在备份之后做整文件复制；“采纳”现有文件也是字节复制，因为它可能持有 ccset 不建模的 OAuth 令牌块。
3. 切换是两步写，`config.toml` 先行。先 `saveModelProvider` 再复制凭据：TOML 失败则什么都没动；反过来可能让 Codex 用新密钥路由到旧端点。

其他要点：

- `wire_api` 只有一个合法值（`responses`，Codex v0.152.0 起），因此是常量而非表单字段；端点必须说 OpenAI Responses API。
- 侧车档案可以合并（`auth_mode` + `OPENAI_API_KEY` 两键写入，其余如采纳来的 `tokens` 块保留）；激活档案时若现场 `auth.json` 不是任何已存档案，先提供“采纳命名”表单（建议名按 `auth_mode` 生成，重名自动加后缀；留空表示不保留但仍会备份）。
- 哪个档案“正在生效”靠字节比较判断，不信任 ccset 写的标记：用户手工改过或 Codex 刷新过的凭据显示为“无档案生效”，而不是过期的名字。
- `cli_auth_credentials_store = "keyring"` 时 Codex 永不读 `auth.json`，ccset 不写 keyring，Status 报告该事实，而不是提供一个无效切换。
- `CODEX_HOME` 只报告不跟随：与本次运行的 home 不一致时 Status 点名错配，防止保存落进 Codex 永远不读的目录还不被发现；命令模式下这种错配直接拒绝写入（ADR 0012）。
- `provider-use.ts` 承载切换流程，TUI 与命令共用：命令的凭据冲突必须显式选择（`--adopt-current-as <名称>` 或 `--replace-current-auth`，ADR 0011），keyring 前置条件按拒绝处理（ADR 0013）。
- Provider id 保留名单（Codex 内置，`merge_configured_model_providers` 拒绝覆盖）：`openai`、`amazon-bedrock`、`amazon-bedrock-runtime`、`ollama`、`lmstudio`、`ollama-chat`。
- 全局托管键：`model`、`model_provider`、`model_reasoning_effort`（建议列表，非封闭）、`approval_policy`、`sandbox_mode`、`model_verbosity`、`model_context_window`。Provider 块托管键：`name`、`base_url`、`wire_api`、`requires_openai_auth`、`request_max_retries`、`stream_max_retries`、`stream_idle_timeout_ms`；API key 存侧车。

## 注册与消息

`src/registry.ts`:

```ts
export const AGENTS: Agent[] = [claudeCode, opencode, codex]
for (const agent of AGENTS) registerMessages(agent.messages)
```

代理的 `messages` 按 locale 分组、键以代理 id 命名空间（`codex.field.adoptName`）；注册表合并时遇重复键抛错，所以不可能静默重定义 shell 文本。每个代理要同时提供 `en` 与 `zh-Hans` 两套，`verify:i18n-zh` 会逐键比对（见[国际化](国际化.md)）。

相关页面：[架构总览](架构总览.md) · [核心模块](核心模块.md) · [TOML 编解码器](TOML-编解码器.md) · [功能一览](功能一览.md)
