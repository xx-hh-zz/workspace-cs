# Design

## Context

- 当前应用采用 Vue 3 + Vite + Tailwind CSS v4 构建，使用 Pinia 管理状态，vue-router hash 模式做页面路由。
- 底部导航目前只有「首页」和「明细」两个入口，位于 `src/App.vue`。
- 路由表位于 `src/router/index.ts`，当前仅包含 `/` 和 `/records`。
- 所有记账记录通过 `src/stores/record.ts` 管理，持久化在 `localStorage` 的 `accounting_records` 键中；`RecordItem.date` 使用 `YYYY-MM-DD` 字符串格式。
- 现有统计展示集中在首页：`SummaryCard.vue` 展示当期（默认本月）汇总，`CategoryChart.vue` 使用 CSS `conic-gradient` 展示分类占比。
- 需求规格详见 `proposal.md` 与 `specs/monthly-statistics/spec.md`。

## Goals / Non-Goals

**Goals:**
- 在不影响现有页面的前提下，新增独立的「统计」页面及底部导航入口。
- 基于现有 `records` 数据只读聚合，展示最近 6 个月收支趋势、当前自然年汇总卡片、分类年度支出排行。
- 通过引入成熟图表库实现趋势折线图，避免自研图表带来的可维护性问题。
- 数据范围、聚合逻辑与展示组件职责清晰分离，便于后续扩展（如 12 个月视图）。

**Non-Goals:**
- 不改动 `record` store 的存储结构、filter 状态与持久化逻辑。
- 不修改首页 `DashboardView.vue`、明细页 `RecordsView.vue`、记一笔弹窗 `RecordModal.vue` 的现有代码。
- 不涉及预算管理、数据导入导出、记录编辑、多币种、数据同步等功能。
- 不做服务端接口或后端存储改造。

## Decisions

### 1. 路由路径
- **Decision**: 新增 `/statistics` 路由，命名为 `Statistics`。
- **Rationale**: 语义清晰，与「首页」「明细」并列；路径使用英文避免编码和 URL 可读性问题。
- **Alternatives considered**: `/stats` 更短但不如 `/statistics` 表意完整，最终选择更自解释的路径。

### 2. 底部导航实现
- **Decision**: 在 `src/App.vue` 的 `<nav>` 中新增第三个 `router-link`，图标使用 `lucide-vue-next` 的 `BarChart3Icon`（或同库其他图表图标）。
- **Rationale**: 与现有导航实现保持一致，不引入新的图标库；高亮逻辑复用 `:class="{ 'text-primary': $route.path === '/statistics' }"`。
- **Alternatives considered**: 抽离独立 `BottomNav.vue` 组件。当前只有两个入口且逻辑简单，暂不重构；后续若导航项继续增加再统一抽离。

### 3. 图表库选型
- **Decision**: 推荐引入 `echarts` 并通过 `vue-echarts` 封装使用。
- **Rationale**: ECharts 功能完整、中文文档丰富、折线图配置灵活；`vue-echarts` 提供 Vue 3 组件化封装，支持响应式更新。
- **Alternatives considered**: Chart.js 体积更小但折线图交互和中文社区资源略逊；D3 过于底层、成本高。最终推荐 ECharts 以平衡功能与开发效率。
- **Trade-off**: 包体积比 Chart.js 略大，但本应用目前无其他重型依赖，影响可接受。

### 4. 数据聚合策略
- **Decision**: 在 `StatisticsView.vue` 内部使用 `computed` 对 `recordStore.records` 进行只读聚合，不修改 store。
- **Rationale**: 统计逻辑属于视图层关注点；不同页面需要不同时间窗口（首页默认本月、统计页最近 6 个月/当前年），放在视图内避免 store 变得臃肿。
- 聚合函数规划：
  - `last6MonthsTrend`: 生成最近 6 个月（含当前月）的 `{ monthLabel, income, expense }[]`。
  - `yearlySummary`: 计算当前自然年的 `income`、`expense`、`balance`。
  - `yearlyCategoryRank`: 按当前自然年支出分类聚合，生成 `{ category, name, amount, percentage }[]` 并降序排列。
- **Alternatives considered**: 在 `record.ts` 中新增只读 computed。考虑到统计页独占这些计算且避免污染 store 的公共 API，先在视图内实现；若未来多个视图复用再下沉到 store 或 composable。

### 5. 组件拆分
- **Decision**: 统计页拆分为以下组件：
  - `StatisticsView.vue`：页面容器，负责数据聚合与布局。
  - `TrendChart.vue`：基于 ECharts 的折线图组件，接收 `trendData` 数组。
  - `YearlySummaryCard.vue`（或复用 `SummaryCard.vue`）：展示年度总收入/总支出/结余。
  - `CategoryRank.vue`：分类支出排行列表，展示名称、金额、百分比。
- **Rationale**: 组件职责单一，便于单元测试和后续复用；`SummaryCard.vue` 已通过 props 接收纯数字，可直接复用展示年度数据。
- **Alternatives considered**: 所有内容写在 `StatisticsView.vue` 中。会导致视图文件过长，不利于维护。

### 6. 空状态与样式
- **Decision**: 趋势图和分类排行在无数据时展示与现有 `EmptyState.vue` 风格一致的提示。
- **Rationale**: 保持视觉一致性，减少用户认知成本。

## Risks / Trade-offs

- **[Risk]** 图表库引入可能增加包体积和首次加载时间。
  - **Mitigation**: 仅注册需要的 ECharts 组件（Line、Tooltip、Grid、Legend 等），通过 tree-shaking 控制体积；构建后检查 `npm run build` 输出的大小。
- **[Risk]** 当前 `recordStore` 的 `filteredRecords` 默认按本月过滤，若被统计页误用会导致数据错误。
  - **Mitigation**: 统计页直接读取 `recordStore.records` 并自行按日期窗口过滤，不依赖 `filteredRecords`。
- **[Risk]** 用户本地时区与 `YYYY-MM-DD` 日期解析存在边界差异（如月初/月末）。
  - **Mitigation**: 使用 `new Date(year, month, 1)` 等本地时间构造函数构造区间，并按 `date` 字符串的年月进行分组，避免 UTC 转换导致的月份偏移。
- **[Risk]** 图表库升级可能带来 API 不兼容。
  - **Mitigation**: 将图表封装在独立组件 `TrendChart.vue` 中，外部通过 props 传入数据；升级时只需在该组件内部调整。

## Migration Plan

- 本变更纯前端新增，无需数据迁移。
- 部署后，已存在的 `localStorage` 记录会被统计页直接读取并聚合，无需用户操作。
- 回滚：删除新增的路由、视图、组件，恢复 `src/App.vue` 和 `src/router/index.ts` 即可。

## Open Questions

- 无。需求范围、技术栈、数据范围、不改动项均已明确。
