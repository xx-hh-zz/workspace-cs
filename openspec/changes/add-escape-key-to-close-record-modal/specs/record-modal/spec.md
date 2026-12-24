# Spec Delta

## Purpose

定义“记一笔”弹窗在可见状态下对 Escape 键的响应行为，确保键盘用户能够便捷关闭弹窗，同时保证关闭后不残留键盘监听、不影响现有关闭方式和表单提交逻辑。

## ADDED Requirements

### Requirement: Escape 键关闭弹窗
当“记一笔”弹窗处于打开状态时，用户按下 Escape 键，系统 SHALL 关闭弹窗。

#### Scenario: 弹窗打开时按 Escape 关闭
- **GIVEN** 用户已点击“记一笔”按钮，弹窗处于可见状态
- **WHEN** 用户按下键盘上的 Escape 键
- **THEN** 弹窗关闭，页面返回到弹窗打开前的状态

### Requirement: Escape 关闭不提交表单
当用户通过 Escape 键关闭弹窗时，系统 SHALL 不保存当前表单内容，也不触发保存成功后的任何副作用。

#### Scenario: 已填写表单时按 Escape
- **GIVEN** 用户在弹窗内已填写金额、选择分类并输入备注
- **WHEN** 用户按下 Escape 键
- **THEN** 弹窗关闭，账目记录列表未新增任何记录，且不显示保存成功提示

### Requirement: 现有关闭方式保持可用
增加 Escape 键关闭后，系统 SHALL 保持原有的遮罩点击关闭、关闭按钮关闭和取消按钮关闭功能不变。

#### Scenario: 点击遮罩关闭弹窗
- **GIVEN** 弹窗处于可见状态
- **WHEN** 用户点击弹窗外部遮罩区域
- **THEN** 弹窗关闭，行为与实现前一致

#### Scenario: 点击关闭按钮关闭弹窗
- **GIVEN** 弹窗处于可见状态
- **WHEN** 用户点击弹窗右上角的关闭按钮
- **THEN** 弹窗关闭，行为与实现前一致

#### Scenario: 点击取消按钮关闭弹窗
- **GIVEN** 弹窗处于可见状态
- **WHEN** 用户点击弹窗底部的“取消”按钮
- **THEN** 弹窗关闭，行为与实现前一致

### Requirement: 弹窗关闭后移除键盘监听
弹窗关闭导致组件卸载后，系统 SHALL 移除为 Escape 键注册的键盘事件监听器，避免在弹窗不可见时继续响应 Escape 键。

#### Scenario: 关闭弹窗后再次按 Escape
- **GIVEN** 弹窗曾经打开，用户已通过任意方式将其关闭
- **WHEN** 用户再次按下 Escape 键
- **THEN** 弹窗不再重新打开或产生其他响应

### Requirement: 键盘监听生命周期绑定弹窗可见性
系统 SHALL 仅在弹窗渲染且可见期间监听 Escape 键；弹窗不可见或卸载后不得监听。

#### Scenario: 弹窗未打开时按 Escape
- **GIVEN** 应用处于首页或明细页，弹窗未打开
- **WHEN** 用户按下 Escape 键
- **THEN** 系统不打开“记一笔”弹窗，也不产生其他与弹窗相关的响应
