# Design

## Context

参见 `proposal.md - Why`。本设计聚焦实现方式。

### 仓库现状与代码依据

- **弹窗挂载方式**：`src/App.vue:29-33` 通过 `v-if="showModal"` 条件渲染 `RecordModal`。当 `showModal` 变为 `false` 时，Vue 会卸载 `RecordModal` 组件，组件内的 `onUnmounted` 钩子会被调用。
- **现有关闭事件**：`src/components/RecordModal.vue` 中定义了 `close` 和 `saved` 两种 emit（第 133-136 行）。当前关闭入口有三处：
  - 遮罩层点击：`@click.self="$emit('close')"`（第 4 行）
  - 关闭按钮：`@click="$emit('close')"`（第 14 行）
  - 取消按钮：`@click="$emit('close')"`（第 104 行）
- **当前无键盘监听**：`RecordModal.vue` 当前 `script setup` 仅导入 `computed` 和 `reactive`（第 121 行），未注册任何键盘事件监听器。
- **保存逻辑**：`save()` 函数（第 170-186 行）校验表单、调用 `store.addRecord`、发出 `saved` 事件并重置表单。Escape 关闭不经过该函数。
- **验证入口**：仓库无测试框架；编码完成后通过 `npm run dev` 手动验证，并通过 `npm run build` 确保 TypeScript 类型检查通过。

## Goals / Non-Goals

**Goals：**
- 在弹窗打开期间，全局监听 `keydown` 事件，检测到 Escape 键时触发 `$emit('close')`。
- 在弹窗关闭（组件卸载）时，清理 `keydown` 监听器，避免内存泄漏和意外触发。
- 保持现有 UX 不变：遮罩点击、关闭按钮、取消按钮、保存按钮的行为与现在完全一致。

**Non-Goals：**
- 不修改 `App.vue` 的弹窗状态管理逻辑。
- 不修改表单字段、校验规则、保存逻辑或数据流。
- 不为弹窗引入 `aria` 之外的新可访问性结构。
- 不要求重置表单；Escape 关闭后的表单状态与点击“取消”一致。

## Decisions

### 决策 1：监听目标使用 `window` 而非弹窗容器

**选择**：在 `RecordModal` 组件挂载时通过 `window.addEventListener('keydown', handler)` 监听，卸载时移除。

**理由**：
- 弹窗内包含多个 `<input>` 元素，焦点可能在任意输入框内。`window` 监听能确保无论焦点在哪里都能捕获 Escape 键。
- 与 Vue 3 组合式 API 生命周期结合，可在 `onMounted`/`onUnmounted` 中成对安装和清理。

**替代方案**：在弹窗根 `div` 上监听 `@keydown`。该方案要求根元素能获取焦点或设置 `tabindex`，否则输入框聚焦时事件不会冒泡到根元素，导致 Escape 失效。因此不采用。

### 决策 2：使用 `event.key === 'Escape'` 判断按键

**选择**：使用 `event.key === 'Escape'` 进行匹配。

**理由**：
- `event.key` 语义清晰，可读性好，且符合现代浏览器标准。
- `event.keyCode` 已废弃，不推荐在新代码中使用。

### 决策 3：关闭时调用 `event.stopPropagation()`

**选择**：在处理器中确认 Escape 键触发关闭后，调用 `event.stopPropagation()`。

**理由**：
- 阻止事件继续冒泡，避免应用后续可能引入的全局 Escape 处理与弹窗关闭逻辑冲突。
- 不调用 `event.preventDefault()`，因为 Escape 关闭弹窗是预期行为，不需要阻止浏览器默认行为（弹窗内无全屏、媒体播放等需要保留默认 Escape 行为的场景）。

## Risks / Trade-offs

| 风险 | 缓解措施 |
|------|----------|
| 键盘监听未清理导致 Escape 在弹窗关闭后仍触发 | 在 `onUnmounted` 中移除监听器；`v-if` 卸载组件时会触发该钩子 |
| 未来新增全局 Escape 快捷键产生冲突 | 关闭时调用 `stopPropagation()`，将弹窗级 Escape 消费在本组件内 |
| 输入框焦点在弹窗内时未触发 | 使用 `window` 监听，不受焦点元素限制 |

## Migration Plan

不适用。本变更为前端组件行为增强，无数据迁移、无 API 变更、无依赖升级。

部署方式：编码完成后运行 `npm run build` 通过 TypeScript 类型检查，再由后续节点按项目流程部署。

## Open Questions

无。
