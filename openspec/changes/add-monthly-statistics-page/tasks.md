# Tasks

## 1. 依赖与基础准备

- [ ] 1.1 安装图表库依赖 `echarts` 与 `vue-echarts`，并运行 `npm install` 确认 `package-lock.json` 同步更新、无安装报错
- [ ] 1.2 在 `src/main.ts` 中按需引入 ECharts 常用组件（Line、Tooltip、Grid、Legend 等）并注册 `vue-echarts` 组件，确认开发服务器 `npm run dev` 可正常启动

## 2. 路由与导航

- [ ] 2.1 在 `src/router/index.ts` 新增 `/statistics` 路由，映射到即将创建的 `StatisticsView.vue`，确认路由配置通过 TypeScript 编译（`npm run build`）
- [ ] 2.2 在 `src/App.vue` 底部导航新增「统计」`router-link`，使用 `BarChart3Icon` 图标，并验证：点击后跳转 `/statistics`、当前路由高亮正确、首页与明细入口行为不变

## 3. 统计页与数据聚合

- [ ] 3.1 创建 `src/views/StatisticsView.vue`，从 `recordStore.records` 只读聚合出：最近 6 个月趋势数据、当前自然年汇总、当前自然年分类支出排行；通过 `console.log` 或临时渲染验证聚合结果与本地记录一致
- [ ] 3.2 创建 `src/components/TrendChart.vue`，基于 `vue-echarts` 渲染收入/支出双折线图，接收 `trendData` props；验证：有数据时展示两条折线，无数据时展示空状态提示
- [ ] 3.3 复用 `src/components/SummaryCard.vue` 展示年度汇总卡片（总收入/总支出/结余），验证数值精确到两位小数、正负结余样式正确
- [ ] 3.4 创建 `src/components/CategoryRank.vue`，按金额降序展示分类年度支出排行（名称、金额、百分比），验证：金额计算正确、百分比之和为 100%、无支出记录时展示空状态

## 4. 集成与回归验证

- [ ] 4.1 在 `StatisticsView.vue` 中集成 `TrendChart`、`SummaryCard`、`CategoryRank`，调整页面布局与间距，确认统计页在常见屏幕尺寸下展示正常
- [ ] 4.2 运行 `npm run build` 确认无 TypeScript 类型错误和构建错误
- [ ] 4.3 手动回归验证：首页汇总卡片与最近记录正常、明细页筛选/删除正常、记一笔弹窗保存后首页/明细/统计页数据同步更新、底部导航三入口切换流畅

## Workflow follow-up

- 在 OpenSpec apply 流程中按任务顺序实施，完成后运行 `openspec validate <change-id> --type change --strict --no-interactive` 并通过校验。
- 实现完成后由人工进行代码审查与功能验收，再归档 Change。
