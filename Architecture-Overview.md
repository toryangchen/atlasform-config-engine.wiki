## 1. 总体架构
AtlasForm 采用 Monorepo + 分层 Schema + 插件化扩展的架构。

核心链路：
1. Proto 定义应用和表单结构
2. 生成共享类型
3. Server 解析并同步为可运行 schema
4. Admin/Web 按 schema 渲染与校验
5. 数据落库并进入 DEV/PRD 生命周期

## 2. Monorepo 结构
- `apps/admin`: 管理台
- `apps/server`: NestJS API
- `apps/web`: Runtime 示例
- `packages/*`: 引擎与共享能力

关键包职责：
- `proto-core`: `.proto` 源文件与生成脚本
- `shared-types`: 共享类型（包含 generated）
- `schema-runtime`: schema 映射层
- `form-engine`: 动态表单渲染层
- `component-registry`: 组件注册中心
- `validation-engine`: 校验构建能力
- `plugin-system`: 插件机制

## 3. 三层 Schema（概念）
- 定义层：Proto（来源）
- 领域层：内部 schema（演进与约束）
- 运行时层：UI schema（渲染与交互）

该分层的目标是避免前端直接耦合 Proto 结构。

## 4. 运行时流程
1. Server 启动后扫描 proto 目录
2. 解析应用与表单并同步到 `forms`
3. Admin 拉取 `/apps` 与 `/apps/:appId/forms`
4. 通过 form-engine 动态渲染页面
5. 提交数据到 `/apps/:appId/data`

## 5. 关键技术决策
- 单应用单集合：简化应用隔离与查询
- DEV/PRD 双态：支持内容发布流程
- 软删除：支持数据恢复
- 前后端双重校验：增强一致性与安全性

## 6. 可演进点
- 从应用级 schema 扩展到页面级 schema
- 引入流程编排与任务节点
- 插件市场化（字段/组件/校验插件）
