# Proposal

## Why

当前用户打开“记一笔”弹窗后，只能通过点击遮罩、关闭按钮或取消按钮来关闭弹窗。对于键盘用户和习惯使用 Escape 键关闭弹窗的用户而言，缺少快捷键支持会降低操作效率，也与常见的弹窗交互惯例不一致。

## What Changes

- 为 `src/components/RecordModal.vue` 增加键盘事件监听：当弹窗处于打开状态时，按下 Escape 键触发与“取消”按钮一致的 `@close` 事件。
- 弹窗关闭（组件卸载）后，移除键盘事件监听，避免在弹窗不可见时仍然响应 Escape 键。
- 现有关闭入口（遮罩点击、右上角关闭按钮、底部取消按钮）的行为保持不变。
- Escape 关闭不提交表单、不保存记录、不重置表单，仅关闭弹窗。

## Capabilities

### New Capabilities

- `record-modal/keyboard-close`: 定义“记一笔”弹窗在打开状态下响应 Escape 键关闭的行为规范，包括生命周期管理和对现有关闭方式的兼容性要求。

### Modified Capabilities

- 无现有规格需要修改（仓库此前无 OpenSpec 规格）。

## Impact

- **受影响文件**：`src/components/RecordModal.vue`（后续编码 Loop 修改）。
- **父组件**：`src/App.vue` 不需要修改，但需要验证 `v-if` 控制下组件卸载后监听已清理。
- **依赖**：无需新增依赖。
- **兼容性**：不影响现有移动端点击、桌面端鼠标关闭流程；不修改表单校验、保存、重置逻辑。
- **可访问性**：提升键盘操作体验；需确保监听仅在弹窗可见期间生效。
