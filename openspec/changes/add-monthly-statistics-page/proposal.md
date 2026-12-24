# Proposal

## Why

用户目前只能通过首页的「本月」汇总卡片和分类占比了解当期财务状况，缺乏跨月度趋势视角与年度层面的收支总结。新增「月度统计报表页」可以让用户直观查看最近 6 个月的收支走势、全年汇总以及分类支出排行，提升记账 App 的数据可视化和财务管理价值。

## What Changes

- 在底部导航新增「统计」入口，与「首页」「明细」并列，点击后进入新的统计页面。
- 新增 `StatisticsView.vue` 页面，集中展示月度统计报表：
  - 最近 6 个月的月度收入/支出趋势折线图（引入 ECharts 等图表库）。
  - 年度汇总卡片：展示当前自然年的总收入、总支出、结余。
  - 分类年度支出排行：按当前自然年支出金额降序展示各分类及占比。
- 新增/复用支撑组件，如趋势折线图组件、分类排行列表组件、年度汇总卡片组件。
- 数据聚合逻辑基于现有 `record` store 中的 `records` 只读计算，不改动 Pinia store 的存储结构与持久化方式。
- 不改动首页 `DashboardView`、明细页 `RecordsView`、记一笔弹窗 `RecordModal` 的现有功能与行为。

## Capabilities

### New Capabilities

- `monthly-statistics`: 月度统计报表能力，包括底部导航入口、统计页路由、最近 6 个月趋势图、年度汇总卡片、分类年度支出排行等用户可见行为。

### Modified Capabilities

- 无。本变更不修改现有功能的需求定义，仅新增能力。

## Impact

- `src/App.vue`：底部导航新增「统计」Tab 入口。
- `src/router/index.ts`：新增 `/statistics` 路由。
- `src/views/`：新增 `StatisticsView.vue`。
- `src/components/`：可能新增趋势图、汇总卡片、分类排行等组件。
- `src/stores/record.ts`：可新增只读 computed 辅助统计聚合，不修改存储结构与 filter 行为。
- `package.json`：实现阶段将新增图表库依赖（如 `echarts` 或 `chart.js`）。
