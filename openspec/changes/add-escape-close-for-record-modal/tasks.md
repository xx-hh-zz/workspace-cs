# Tasks

## 1. 键盘事件监听实现

- [ ] 1.1 在 `src/components/RecordModal.vue` 的 `script setup` 中导入 `onMounted` 和 `onUnmounted`，并在挂载时通过 `window.addEventListener('keydown', handleKeydown)` 注册监听器，卸载时移除。验证方式：查看代码中 `addEventListener` 与 `removeEventListener` 成对出现且处理器为同一引用。
- [ ] 1.2 实现 `handleKeydown` 处理器：当 `event.key === 'Escape'` 时调用 `$emit('close')` 并执行 `event.stopPropagation()`。验证方式：在浏览器 DevTools 中打开弹窗，按下 Escape，确认弹窗关闭且控制台无异常。

## 2. 行为回归与验证

- [ ] 2.1 验证现有关闭方式未回归：分别点击遮罩、右上角关闭按钮、底部取消按钮，确认弹窗均可关闭且不保存表单。验证方式：手动在 `npm run dev` 启动的页面中执行三种关闭操作，观察账目列表无新增记录。
- [ ] 2.2 验证弹窗关闭后不再响应 Escape：关闭弹窗后再次按下 Escape，确认弹窗不会重新打开。验证方式：手动在浏览器中按 Escape，观察 `RecordModal` 组件不再渲染。
- [ ] 2.3 验证表单未提交：在弹窗内填写金额、选择分类后按 Escape，确认账目列表未新增记录且未出现保存成功提示。验证方式：手动填写表单并按 Escape，检查列表与 toast 状态。
- [ ] 2.4 运行 `npm run build` 确保 TypeScript 类型检查与生产构建通过。验证方式：命令退出码为 0，无类型错误。

## Workflow follow-up

- 本规格节点不实施上述编码任务；由后续编码 Loop 消费本 Change 并完成实现。
- 编码完成后由独立节点归档 Change，不在本节点执行归档。
