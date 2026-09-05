# 用户界面层（src/ui）

UI 是一个**导航栈，不是路由器**。它只渲染 `types.ts` 定义的五种屏幕，不认识任何具体代理。

## App.tsx —— 根组件

- 代理选择：显式 `--agent <id>` 生效；注册表只有一个代理时跳过选择屏（PRD 4.1）；否则显示 `AgentSelect`。
- 每次选中代理后异步跑 `detect(ctx)`，把“是否检测到该代理”显示在主菜单上（失败只是显示未知，不挡菜单）。
- 页眉绘制导航路径：把栈上各 Frame 的标题用分隔符连接；超过视口宽度且段数 > 2 时，从前面省略为 `…`,**保留最后两级**。Frame 的标题因此是面包屑，不只是标题。
- `Esc` / `Cancel` 共享同一条退出规则：当前是表单且有未保存修改 → 弹出“放弃修改？”询问；否则弹栈或退出。
- 放弃修改询问渲染时表单**仍挂载但隐藏**(`display: none`)——卸载会丢弃草稿。

## useScreens.ts —— 导航栈（两条承重规则）

栈上每个元素是 `Frame { screen, reload? }`:

1. **Frame 只在产出的屏幕是 `list` 或 `status` 时保留 `reload` 任务**，因为重跑它们是读；保存成功的消息屏绝不携带 reload——从它后退绝不能重放它背后的写入。后退到携带 reload 的 Frame 会重跑任务，让“保存后回到 Provider 列表”显示刚写入的文件；重读失败则**替换**该 Frame 而非堆叠，否则每次 Esc 都会重新触发失败。
2. **`confirm` 结果堆叠而不是取代栈顶**(错误屏同理)。`App.submit` 先把提交的值停到表单 Frame 上（`setTop`），再 `replace(submit)`——两者合起来，拒绝“备份后重新开始”会回到仍持有用户所输入令牌的表单。**拒绝一次破坏性写入绝不能让用户丢失输入。**

任务抛错时返回错误屏：它**堆叠**在栈顶，产生它的屏幕仍在下面一层 Esc 之遥——一次瞬态失败（磁盘满、只读目录）不能丢掉用户刚输入的令牌。

## 五种屏幕与其视图

| Screen | 视图 | 说明 |
| --- | --- | --- |
| `list` | `SelectList` | `ListItem[]`(每项携带 `run()`)；空列表显示 `empty` 提示 |
| `form` | `ReviewForm` + `Field` | `FieldSpec[]` 驱动；显示基线对比标记与帮助行 |
| `status` | `Status` | 分节的只读信息 + 可选动作项；行数极矮（< 7 行）时进入紧凑模式（去页眉、去内边距） |
| `confirm` | `Prompt`(Views.tsx) | 确认文案 + 确认/取消；**光标初始停在安全行**，误按 Enter 不会清空备份或发送令牌 |
| `message` | `Message`(Views.tsx) | 成功 / 错误 / 信息 / 警告四种色调 |

其他要点：

- **数字快捷键 `1`–`9` 按当前可见行重新编号**，按键永远无法选中窗口外的行（ADR 0002 的直接推论：印在行上的数字与按下它的效果永不矛盾）。
- 忙碌态显示 `Busy`(旋转帧 + 无密文描述)，期间禁用输入。

## useReviewForm.ts —— 表单状态机

把表单的全部状态集中在一份 hook 里：行序列与焦点、Advanced 折叠开关、逐字段校验、行窗口、`ctrl+s`，以及“值与磁盘基线不同则显示 `*` 变更标记”。`ReviewForm.tsx` 因此只剩绘制。焦点 gutter 做了等宽填充，标记的增减不会引起同行文本横移。

## Viewport.tsx —— 终端尺寸与窗口化（ADR 0002）

- ccset **不独占终端**：输出保持流式滚动，只把长区域（列表行、Status 分节、表单行）裁剪到视口预算内，窗口外用一行 `Showing x-y of n` 计数说明。
- `useTerminalViewport` 读取 stdout 尺寸并监听 `resize`；测试可用 `viewport` prop 固定。
- `windowAround(items, focused, rows)`：窗口始终把**焦点行**保持在其中。
- `WindowRegion`：窗口化区域外套一个溢出隐藏的定高容器；`SelectList`、`Status`、`ReviewForm` 全部经它绘制——直接渲染条目的区域会撑爆矮终端。
- Status 的可选项固定钉在窗口化区域之下，因为“藏起一个动作”比“藏起一行状态”更糟。

## terminal.ts —— 终端能力（字形、颜色、折叠）

- `Terminal` = 字形集 + 颜色集 + busy 帧 + `fold()`。焦点色曾在六个文件里各写一份，如今只此一处。
- 两套字形：`UNICODE_GLYPHS`(`❯`、`›`、`•` 等)与 `ASCII_GLYPHS`(`>`、`(*)`、`*` 等)；变更标记 `*` 两套相同，因为帮助文案按字面引用它。
- `CCSET_ASCII=1`(在 `cli.tsx` 边界读取)选择 ASCII 集；`fold()` 只折叠**英文目录**中实际用到的非 ASCII 字符（`↑↓←→ · — … •`），**中文一律原样通过而不被转写**。
- 颜色只有一套：终端能**画**什么与能**上色**什么是两回事。单色模式刻意缺席——Ink 已遵循 `NO_COLOR`，再做一个开关只会制造分歧。
- 每个绘制点都要经过 `fold()`；新的用户可见字符串若跳过它就会破坏 ASCII 门（`verify:ui-render` 会在 ASCII 模式断言每个 Rendered paint 可打印）。

## keymap.ts —— 按键绑定 + 模块加载自检

每种屏幕一套绑定（`list` / `form` / `status` / `message` / `confirm`），由绑定表生成页脚帮助行。模块加载时自检：绑定键重复或引用不存在的 i18n 键 → **启动即抛错**，按键错误在画错页脚之前就失败。

## i18n 的衔接

所有用户可见字符串经 `t()` 解析；字段标签与帮助文本以 `labelKey`/`helpKey` 间接引用。`t()` 在键缺失时返回键本身而非抛错——拼写错误退化为可见的字面量而不是崩溃。详见[国际化](Internationalization.md)。

相关页面：[架构总览](Architecture.md) · [Agent 集成](Agent-Integrations.md) · [安装与快速开始（按键）](Getting-Started.md)
