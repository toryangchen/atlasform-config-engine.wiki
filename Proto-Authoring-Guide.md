本页说明如何通过 proto 新增和维护应用。

## 1. 基本流程
1. 在 `packages/proto-core/proto` 新建或修改 `.proto`
2. 执行 `pnpm proto:gen`
3. 重启 server（或触发同步）
4. 在 Admin 查看应用与表单变化

## 2. 一文件一应用
- 每个 proto 文件对应一个 app
- 文件名默认作为 appId

## 3. 应用级元信息
建议在文件级设置：
- `app_name`
- `app_description`

用于：
- 侧边菜单展示应用名
- 应用管理页展示名称与描述

## 4. 根表单约定
- 每个应用至少有一个 root message 用于表单渲染
- message 字段决定 form 字段

## 5. 字段设计建议
- 唯一标识字段建议显式声明并固定
- 列表展示字段只保留关键业务字段
- 复杂对象适度拆分，避免过深层级

## 6. 变更策略建议
- 结构升级优先向前兼容
- 历史数据不强制迁移，编辑时按新结构保存
- 大变更建议先灰度验证

## 7. 详细注解参考
字段注解、widget、校验映射等细则请维护在本 Wiki 的专题页：
- Widgets & Form Components
- Validation Rules
