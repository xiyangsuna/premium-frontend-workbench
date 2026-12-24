# premium-frontend-workbench

精品数据工作台前端 skill：把 dashboard / admin console / 巡检台账做成精品——白底单色、8px 间距、单主色、KPI 口径可见、证据可追、截图验收。

源于 AI 数据采集与分析工作台（[ai-data-workbench](https://github.com/xiyangsuna/ai-data-workbench)）三轮前端重做的沉淀：粗制滥造的来源是彩虹 KPI、深墨侧栏、渐变粗条、卡片堆叠；精品来自层级、间距、一致性。

## 技术栈
React + Vite + TypeScript · Tailwind CSS v4 · shadcn/ui + Radix · Lucide · TanStack Query/Table · Recharts

## 使用
把 `SKILL.md` 放进你的 agent skills 目录（如 `~/.muse/skills/premium-frontend-workbench/` 或项目 custom-skills），做工作台前端时触发。配合 `frontend-design`（审美方向）与 `ui-ux-pro-max`（数据密度/状态/无障碍）效果最佳。

## 内容
- `SKILL.md` — 铁律、信息架构、技术栈、验收门禁、反模式
- `references/checklist.md` — design token 起步值 + 验收勾选清单
- `examples/` — 参考实现：台账 token CSS、shadcn 风格组件、Recharts 图表

## License
MIT
