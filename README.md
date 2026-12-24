# premium-frontend-workbench

> 精品数据工作台前端 Skill —— 把 dashboard / admin console / 巡检台账做成精品：白底单色、8px 间距、单主色、KPI 口径可见、证据可追、截图验收。

**English:** A premium data-workbench frontend skill for AI agents. Build dashboards, admin consoles, and inspection ledgers with a white-background audit-ledger style, a single accent color, an 8px spacing system, visible KPI formulas (numerator/denominator), evidence-traceable detail views, and screenshot-gated acceptance. Stack: React + Vite + TypeScript, Tailwind CSS v4, shadcn/ui + Radix, Lucide, TanStack Query/Table, Recharts.

源于 AI 数据采集与分析工作台（[ai-data-workbench](https://github.com/xiyangsuna/ai-data-workbench)）三轮前端重做的沉淀：粗制滥造的来源是彩虹 KPI、深墨侧栏、渐变粗条、卡片堆叠；精品来自**层级、间距、一致性、口径可见、证据可追**，不是堆特效。对标 Linear 的秩序、Stripe 的数字排版、Vercel 的克制。

## 适用场景 / 触发条件

**触发（用这个 skill）：**

- 新建或重做数据工作台、分析看板（dashboard）、管理后台（admin console）、巡检/任务台账、异常中心
- 页面有 KPI 指标、筛选 + 表格、任务详情、状态/证据/审计呈现
- 用户反馈前端「太垃圾 / 粗制滥造 / 不高级」，要求精品页面
- 关键词：精品前端、工作台、看板、台账、KPI 口径、证据追溯、状态呈现、截图验收

**不触发：**

- 纯后端 / API / 数据管道（无界面）
- 营销落地页、品牌官网、游戏/H5 活动页（审美逻辑不同，用通用 frontend-design）
- 移动端原生 App

## 核心铁律（摘要，完整版见 SKILL.md）

1. **白底单色系统**：`#fafafa` 页底 + 白面板 + 细线分隔 + 极轻阴影；一个主色，颜色只表达状态。禁止彩虹 KPI 卡、深墨侧栏配彩卡、大渐变、玻璃拟态。
2. **一个记忆点**：全站只留一处高饱和点缀（如证据原文荧光黄高亮），其余安静。
3. **8px 间距系统**：边距/内边距/行高/间隙全是 4 的倍数，同层级一致。
4. **五级字号固定**：页题 22 / KPI 27 / 正文 13.5–14 / 次级 12.5 / 注脚 11.5；数字 `tabular-nums`，长 ID 截断可复制。
5. **KPI 公式分母可见**：每个指标紧跟口径注（分子/分母/时间窗），如「提及率 74.44%（99/133）」。没口径的数字不许上屏。
6. **状态三件套**：文字 + 图标/圆点 + 颜色；异常写原因 + 下一步；禁止裸 JSON 上屏，错误说人话。
7. **动效克制**：hover/focus 120–200ms，图表入场 ≤700ms，骨架屏加载，尊重 `prefers-reduced-motion`。

## 技术栈

| 层 | 选型 | 说明 |
|---|---|---|
| 框架 | React + Vite + TypeScript | 生产构建 API 同源相对路径，构建后 grep `localhost:8000` 必须为空 |
| 样式 | Tailwind CSS v4（`@tailwindcss/vite`） | utilities 与 CSS design token 共存；已有排版时不引 preflight |
| 组件 | shadcn/ui 源码进仓 + Radix 原语 | Button/Card/Badge/Select/Tabs/Drawer/Skeleton/Tooltip/Progress/Separator；cva + clsx + tailwind-merge；hover/focus/disabled/loading 四态齐全 |
| 图标 | Lucide | 统一 15–16px、同一线宽，不混套、不用 emoji 当图标 |
| 数据 | TanStack Query v5 | 缓存/重试、筛选自动重取、写后 invalidate、骨架屏 |
| 表格 | TanStack Table v8 | 列定义/排序/筛选/服务端分页；紧凑行高、状态小药丸、不横滚溢出 |
| 图表 | Recharts（或 ECharts） | 只做解释口径的三类图；标题+单位+分母+tooltip 分子分母齐；`React.lazy` 拆包 |

补库顺序：design token → shadcn/Radix 组件 → Lucide → Query/Table → 图表。不为补库改 API 契约与状态逻辑；借成熟开源，不自研轮子。

配合使用：`frontend-design`（审美方向）+ `ui-ux-pro-max`（数据密度/状态/无障碍），本 skill 是两者落到工作台的执行标准。

## 安装

把本仓库放进你的 agent skills 目录（目录名保持 `premium-frontend-workbench`）：

```bash
git clone https://github.com/xiyangsuna/premium-frontend-workbench.git \
  ~/.muse/skills/premium-frontend-workbench
```

或项目级 custom-skills：

```bash
git clone https://github.com/xiyangsuna/premium-frontend-workbench.git \
  ~/workspace/custom-skills/premium-frontend-workbench
```

`SKILL.md` 头部的 `name` / `description` 即触发描述，agent 按 description 自动匹配；也可显式点名「用 premium-frontend-workbench 做这个工作台」。

## 目录结构

```text
premium-frontend-workbench/
├── README.md                  # 本文件：定位、触发、安装、验收、许可证
├── SKILL.md                   # Skill 本体：铁律、信息架构、技术栈、验收门禁、反模式
├── LICENSE                    # MIT
├── references/
│   └── checklist.md           # design token 起步值 + 逐项验收勾选清单
└── examples/                  # 参考实现（源自 ai-data-workbench 前端 v4 真实代码）
    ├── README.md              # examples 说明与接入方式
    ├── tokens-and-ledger.css  # 台账 design token + KPI 带/表格/状态样式
    ├── ui.tsx                 # shadcn/ui 风格组件（Radix Select/Progress 等）
    └── charts.tsx             # Recharts 漏斗 + 分组对比（tooltip 带分子/分母）
```

## 信息架构（默认版式）

- **App Shell**：白侧栏细线（图标导航 + 异常计数徽标 + 底线原则 + 后端状态）+ 白底主区，内容 max-width ~1440 居中
- **总览**：KPI 一条台账带（竖线分隔，非独立彩卡）→ 漏斗（应有→执行→采集→分析→有效完成）+ 分组对比细条 → 异常入口
- **列表**：筛选（Radix Select）+ 任务表（状态药丸、关键字段不折行）+ 分页
- **详情**：分段呈现三维状态 / attempt 时间线 / 证据纸面底+荧光高亮 / AI 解析审计；空状态写清下一步
- **异常中心**：异常优先排序，原因人话化，修复动作明确，修复后指标变化可见且持久化

## 验收门禁（截图不过不交付）

1. 构建通过，`dist` 无 `localhost:8000`；后端测试全过；联调真实数据数字不变。
2. 固定截图集：`01` 总览 / `02` 列表 / `03` 详情证据 / `04` 异常中心（+ 筛选/空/失败态），逐张自查：
   - 第一眼懂 KPI 口径（3 秒说清分母）
   - 3 秒找到异常入口，详情能追到证据原文
   - 无重叠、无截断、无横滚、无裸 JSON、无灰字看不清（对比度 ≥ 4.5:1）
   - focus 可见、键盘可达、图标有 `aria-label`
3. 截图先给用户 verdict，再集成/推送。用户说粗制滥造时先认、砍装饰来源，再谈加东西。

逐项勾选版见 [`references/checklist.md`](references/checklist.md)。

## 反模式

彩虹 KPI、渐变粗条、卡片堆叠同阴影、深色侧栏抢戏、emoji 图标、裸 JSON、口径藏 tooltip、图表无单位分母、表格横滚、12px 以下正文、灰底灰字、动效炫技、只装依赖不真接入。

## 参考实现

- [xiyangsuna/ai-data-workbench](https://github.com/xiyangsuna/ai-data-workbench) — AI 数据采集与分析工作台（144 逻辑任务 / 完成率 / 提及率 / 异常巡检），本 skill 的 examples 源自其前端 v4。

## 仓库元数据（About）

- **Description**：精品数据工作台前端 Skill — 白底台账风、单主色、8px 间距、KPI 口径可见、证据可追、截图验收（React + Tailwind + shadcn/ui + TanStack + Recharts）
- **Topics**：`agent-skill` `frontend` `dashboard` `admin-console` `design-system` `react` `typescript` `tailwindcss` `shadcn-ui` `radix-ui` `lucide` `tanstack-query` `tanstack-table` `recharts` `data-workbench`
- **Homepage**：https://github.com/xiyangsuna/ai-data-workbench

## License

[MIT](LICENSE) © 2026 xiyangsuna
