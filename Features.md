# 功能一览

主菜单由注册表生成，每个代理提供一组动作。共同的模式是：**状态（Status）只读**，凡写入都先备份，凡表单都从磁盘现有值播种。

## Claude Code

| 菜单项 | 触碰的文件 |
| --- | --- |
| 全局设置 | `~/.claude/settings.json` |
| Provider | `~/.claude/settings.<名称>.json` —— 新增、编辑、列表 |
| 状态 | 读取以上全部及 `~/.claude.json`,**不写任何东西** |
| 测试连接 | 向你选择的一个 Provider 发一次选择性（opt-in）请求 |

### 全局设置（`~/.claude/settings.json`）

托管键（完整清单声明于 `src/agents/claude-code/manifest.ts`，此处是磁盘键名）：

| 键 | 类型 | 模板默认值 | 何时删除 |
| --- | --- | --- | --- |
| `env.HTTPS_PROXY` | 字符串 | `http://127.0.0.1:7890` | 关闭代理时 |
| `env.HTTP_PROXY` | 字符串 | `http://127.0.0.1:7890` | 关闭代理时 |
| `env.CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | `"1"`/`"0"` | `"1"` | 选为“不托管”时 |
| `env.CLAUDE_CODE_ATTRIBUTION_HEADER` | `"1"`/`"0"` | `"0"` | 选为“不托管”时 |
| `env.DISABLE_INSTALLATION_CHECKS` | `"1"`/`"0"` | `"1"` | 选为“不托管”时 |
| `env.ENABLE_TOOL_SEARCH` | `"1"`/`"0"` | `"1"` | 选为“不托管”时 |
| `cleanupPeriodDays` | 数字 | `720` | 留空即删除 |
| `model` | 字符串（自由文本 + 建议） | `opus[1m]` | 清空即删除 |

env 开关是三态选择：**开 / 关 / 不托管**。“不托管”意味着 ccset 从此不再碰这个键，把它交还给用户。

文件里其他一切——`hooks`、`statusLine`、`permissions`、`enabledPlugins`、手工设置的 `env` 变量以及任何 ccset 没听说过的键——在每一层嵌套都原样保留（`env` 按键合并，绝不整体替换）。

### Provider(`~/.claude/settings.<名称>.json`)

- **核心字段：** `env.ANTHROPIC_BASE_URL`(必填)、`env.ANTHROPIC_AUTH_TOKEN`(必填，掩码输入与显示)、`model`(自由文本，无默认值——留空则省略该键，继承全局 `model`)。
- **高级字段**(默认折叠，留空省略):`fallbackModel`(CSV)、`env.ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` / `ANTHROPIC_DEFAULT_HAIKU_MODEL`(路由器模型重映射)。
- **名称校验：** 允许 `[A-Za-z0-9_-]+`；拒绝空串、路径分隔符以及保留名 `local` 和 `json`(`local` 会撞上 Claude Code 惯用的 `settings.local.json`)。
- 模型字段是**带建议的自由文本**，不是封闭列表——真实路由器配置会使用 curated 列表无法预料的名字。
- 编辑已有 Provider 用同一个播种表单，没有“覆盖还是合并？”的询问；未托管键照常存活。

`~/.claude.json` 的处理规则：文件缺失时创建 `{"hasCompletedOnboarding": true}`；已存在时**只读**，若 `hasCompletedOnboarding` 缺失或为 false,ccset 打印一行修复命令让用户自己执行，而不是代写。原因见[数据安全不变量](Invariants-and-Errors.md)。

### 测试连接（Claude Code 独有）

- 独立菜单动作，绝不由保存触发，也绝不自动执行。
- 发送前显示目标主机并请求确认。
- 用全局 `fetch` 向 `<base_url>/v1/messages` 发一个最小请求（短超时，10 秒），报告 HTTP 状态码与一行解读（可达 / 认证被拒 / DNS 失败 / 超时等）。
- **响应体被丢弃不读**——它可能回显令牌或包含用户会截图的 Provider 侧细节。只有状态码离开这个函数。

## opencode

| 菜单项 | 触碰的文件 |
| --- | --- |
| 全局设置 | `~/.config/opencode/opencode.json` —— model、small_model、share、autoupdate、username、disabled_providers |
| Provider | 同一文件中的 `provider.<id>` 块 —— 新增、编辑、列表 |
| 状态 | 读取以上内容，**不写任何东西** |

- opencode 把**所有 Provider 放在同一份文档**里（而不是一个 Provider 一个文件），因此编辑某个 Provider 只重写那个块；Provider 发现方式是对象键而非文件通配。
- `provider.<id>.models` 映射**按键合并**：磁盘上已有的模型 id 保留它自己的设置，新 id 添加为 `{}`，从列表中移除的 id 被删除。整体写回会丢弃每个模型的独立设置。
- `autoupdate` 写成真正的 JSON 布尔值（表单领域是字符串，`"false"` 会被当作真值）。
- **`opencode.jsonc` 永不写入。** opencode 也会加载 `.jsonc`，其 schema 允许注释，而注释无法在 `JSON.parse` 往返中存活。若该文件存在，Status 会点名它并警告“保存的可能不是 opencode 实际读取的配置”；哪个文件生效是**未验证项（U6）**，在弄清想要哪个文件之前不要依赖写入结果。
- opencode 遵循 `XDG_CONFIG_HOME`(相对本次运行解析的 home)。
- **没有测试连接：** 自定义 Provider 的线上协议来自用户指定的 SDK 包，不存在一个 ccset 可以诚实探测的单一端点。

## Codex CLI

| 菜单项 | 触碰的文件 |
| --- | --- |
| 全局设置 | `~/.codex/config.toml` —— model、provider、reasoning effort、approval policy、sandbox mode 等 |
| Provider | 同文件中的 `[model_providers.<id>]` 表 + 每个 Provider 一份已存凭据 —— 新增、编辑、切换 |
| 状态 | 读取以上内容及 `~/.codex/auth.json`,**不写任何东西** |

### 关键行为

- **API key 不进 `config.toml`，因为 Codex 不在那里读它。** Codex 解析凭据的顺序是 `env_key` → `experimental_bearer_token` → 环境的 `auth.json`，且只在块上带 `requires_openai_auth = true` 时才走最后一条。ccset 走第三条：把密钥存进 `~/.codex/auth.<id>.json` 侧车文件（mode `0600`），并在 Provider 块上写 `requires_openai_auth = true`(每次保存都从常量重新断言，不信任磁盘现状)。
- **使用此 Provider(切换)是两步写，`config.toml` 先行。** 先写 `model_provider` 指向新块，再把侧车凭据整文件复制为 `~/.codex/auth.json`。只换密钥会让 Codex 用新凭据调旧端点；TOML 先写则失败时什么都没动。
- `auth.json` 是**整文件替换，从不编辑**——Codex 在登录和令牌刷新时重写它。若现有内容不是 ccset 存的（ChatGPT 登录、手工设置的密钥），切换前会先给一个名字把它保存为可切回的配置档案（字节级复制，OAuth 令牌块原样保留）；无论如何都会先备份。
- Provider 块写出 `wire_api = "responses"`——Codex v0.152.0 起唯一接受的值，端点必须支持 OpenAI Responses API。内置保留 id(`openai`、`amazon-bedrock`、`ollama`、`lmstudio` 等)不可用作 Provider id。
- **`cli_auth_credentials_store = "keyring"` 时 Codex 永不读 `auth.json`**，而 ccset 无法写 keyring 条目——Status 如实报告，而不是提供一个无效的切换。
- 保存时若表单密钥字段非空，密钥同时写入侧车档案（`auth_mode = "apikey"`），已有侧车中其他内容（如采纳来的 `tokens` 块）按清单合并保留。
- **没有测试连接：** ccset 自带的探针是 Anthropic 形状的，对 Responses API 端点发不出一个诚实的请求。

## 共同的写入纪律

对三个代理一致，细节见[数据安全不变量与错误处理](Invariants-and-Errors.md)与[安全模型](Security.md):

- 未托管键（任意嵌套层级）每次写入都存活；**空白即省略**(不写 `null`、不写 `""`);**关即删除**(关掉代理就删掉 `HTTP_PROXY`/`HTTPS_PROXY`，而不是留一个空值)。
- 写入前立即重读目标文件；写入是原子的（同目录临时文件 + `rename()`）；POSIX 上权限 `0600`。
- 每次写入先备份到 `<代理配置目录>/backups/ccset/`，每文件保留 10 份，最旧的被裁剪。
- 无法解析的目标文件绝不会被静默覆盖——会询问是否备份后重新开始，决定权在用户。

## Windows

尽力而为、未经充分验证。代码层面是 Windows 正确的（`os.homedir()`、`path.join`、无 shell 调用），目标是 Windows Terminal 与 PowerShell;`cmd.exe` 不在范围。

**`0600` 保证仅限 POSIX。** Node 的 `fs.chmod` 在 win32 上只能切换只读位：owner/group/other 未实现，NTFS ACL 不受影响。Windows 上含令牌的设置文件继承父目录的 ACL，如有需要请自行收紧 `%USERPROFILE%\.claude` 等目录。
