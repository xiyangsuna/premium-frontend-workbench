# examples — 参考实现

源自 [ai-data-workbench](https://github.com/xiyangsuna/ai-data-workbench) 前端 v4 真实代码，脱敏通用部分，可直接借鉴接入（非完整可运行工程，需配合 React + Vite + TypeScript 项目）。

| 文件 | 内容 | 接入 |
|---|---|---|
| `tokens-and-ledger.css` | 台账 design token（颜色/字号/间距）、KPI 台账带、表格、状态药丸、证据高亮样式 | 引入全局样式，token 按项目主色微调 |
| `ui.tsx` | shadcn/ui 风格组件：Button/Badge/Card/Skeleton/Separator + Radix Select/Progress，cva+clsx+tailwind-merge | 复制到 `src/components/ui.tsx`，装 `@radix-ui/react-select`、`@radix-ui/react-progress`、`class-variance-authority`、`clsx`、`tailwind-merge` |
| `charts.tsx` | Recharts 任务漏斗 + 分组提及率横条，tooltip 带分子/分母 | 复制到 `src/components/charts.tsx`，装 `recharts`，用 `React.lazy` 拆包 |

验收口径：图表标题/单位/分母齐全，KPI 数字旁口径注可见，状态文字+图标+颜色三件套。完整标准见上级目录 `SKILL.md` 与 `references/checklist.md`。
