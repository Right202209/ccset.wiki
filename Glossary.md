# 术语表

本项目在 [CONTEXT.md](../CONTEXT.md) 中维护一套受控词汇。写文档、issue 或 PR 时使用这些词条；**避开**每个词条下列出的同义词。

## 范围与维护

| 术语 | 定义 | 避免使用 |
| --- | --- | --- |
| **核心用户（Core user）** | 为编码代理配置第三方 API 服务的个人开发者 | 企业管理员、所有 Claude Code 用户 |
| **Provider** | 核心用户选择的第三方 API 服务，经由某个 Agent 的配置访问。依 Agent 不同，它要么是独立文件（Claude Code 的 `settings.<名称>.json`），要么是单一配置文档里的一个块（opencode 的 `provider.<id>`、Codex 的 `[model_providers.<id>]`） | Agent、model |
| **Auth profile(认证档案)** | ccset 为某个 Provider 保存的凭据，存放在 ccset 自有的文件里，与 Agent 的活跃凭据分开。Codex 是最需要这个词的场景：其密钥不在配置文档里，因此档案存于 `~/.codex/auth.<id>.json`，切换 Provider 时复制到 `auth.json`。Auth profile **永远不是** Agent 实际读取的那个文件 | credential、login、account |
| **Codec(编解码器)** | 针对一种序列化格式读取与写入配置文档的方式。编辑原文而非重新序列化解析结果的 Codec 是**保格式的**;ccset 的 TOML Codec 就是，因为注释与键序是“未托管键存活”必须覆盖的一部分 | parser、serializer、file format |
| **Agent** | ccset 能读取或写入其配置的编码工具，当前是 Claude Code、opencode 与 Codex CLI | Provider |
| **Managed key(托管键)** | Agent 配置中 ccset 会写的路径，在该 Agent 的 `manifest.ts` 里声明一次。文件中其余一切都是未托管的，每次写入都原样存活。写托管键意味着**写叶子，不写其父级** | supported field、known key |
| **Supported platform(受支持平台)** | 项目打算持续保持可用的平台。平台专属变更需要该平台上的发布阻塞级验证 | probably compatible、best-effort platform |
| **Best-effort platform(尽力而为平台)** | ccset 的设计不排斥它，但其上的失败不阻塞发布，也可能保持未修 | supported platform |
| **Verified environment(已验证环境)** | 某项已记录检查通过时的具体 Agent 版本、Node.js 版本、操作系统、终端与 shell 组合。它是**证据**，不是一般性的兼容承诺 | supported version、compatibility window |
| **Implementation proposal(实现提案)** | 其实现本身就是变更 ccset 范围之提案的 Pull Request。可以不先开 issue 直接提交，且不预设会被接受 | approved feature、committed roadmap item |
| **Provider-specific behavior(Provider 专属行为)** | 为某个具名 Provider 而非一般 Anthropic 兼容配置模型存在的配置或交互逻辑 | agent integration、general provider capability |
| **Experimental integration(实验性集成)** | 有真实用户场景、但缺乏足以称为受支持的持续验证的 Agent 或平台集成。可能被更改、降级或移除 | supported integration、permanent integration |
| **Release blocker(发布阻塞项)** | 涉及数据丢失、凭据暴露、无法启动或强制性发布检查失败的已知缺陷。无论排期如何都阻止发布 | ordinary bug、known limitation |
| **Core flow(核心流程)** | 从启动 ccset 到读取、审查并安全写入配置（包括随后的激活命令）的交互路径 | every menu action、exhaustive manual test suite |

## 界面

| 术语 | 定义 | 避免使用 |
| --- | --- | --- |
| **Screen(屏幕)** | 一个 Action 返回给核心用户操作的数据——`form`、`list`、`status`、`confirm`、`message` 之一。渲染它的组件是 **View**，绝不是 Screen | page、dialog |
| **Frame(帧)** | 导航栈上的一个 Screen。Esc 弹出一个 Frame | rendered paint、history entry |
| **Rendered paint(绘制帧)** | 终端的一次绘制。与 Frame 不同：Frame 是导航中的**位置**，绘制帧是渲染中的**时刻** | frame、screenshot |
| **Viewport(视口)** | 窗口化区域被裁剪到的行与列预算。ccset 不独占整个终端，所以 Viewport 约束的是一个**区域**，绝不是应用 | screen size、full screen |
| **Terminal capability(终端能力)** | 核心用户面前的终端能渲染什么：字形集与颜色集。它是**环境的属性**，不是用户偏好 | theme、style |

## 其他惯用词

- **托管写入（ManagedWrite）**:`{ path, value }`;`value: undefined` 表示**删除**该键。
- **播种（seed）/产出（emit）**：磁盘 JSON → `FormValues` 叫 seed;`FormValues` → `ManagedWrite[]` 叫 emit。
- **基座（base）**：写入前立即重读到的配置状态（`LoadedConfig`，含解析数据与 TOML 原文）。
- **重新开始（start fresh）**：对解析失败目标的确认动作——备份原件后以空基座重写。
- **采纳（adopt）**：把 Codex 现场凭据按用户命名的名字字节级复制为 Auth profile，使其可切回。
- **侧车（sidecar）**:ccset 自有、紧邻 Codex `auth.json` 的 `auth.<id>.json` 凭据档案。
- **Clear ccset backups**：各代理 Status 屏上的动作，只删除 ccset 创建的备份与残缺副本。

相关页面：[项目概述](Overview.md) · [架构总览](Architecture.md) · [数据安全不变量与错误处理](Invariants-and-Errors.md)
