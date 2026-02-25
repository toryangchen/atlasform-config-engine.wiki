## 1. 存储模型
- 每个 app 对应一个同名 Mongo collection
- 表单元数据统一存储在 `forms` 集合

## 2. forms 集合（元数据）
关键字段：
- tenantId
- appId
- formName
- version
- status
- schema
- createdAt/updatedAt

## 3. app 数据集合
关键字段：
- tenantId
- appId
- formName/version（DEV）
- data（DEV）
- prdFormName/prdVersion/prdData/prdUpdatedAt
- deletedAt
- createdAt/updatedAt

## 4. DEV/PRD 生命周期
- 新增/编辑：写 DEV
- 发布：DEV 覆盖 PRD
- 删除：逻辑删除（DEV/PRD 不可见）
- 恢复：编辑并保存后恢复到 DEV

## 5. 结构演进策略
- proto 更新后，表单结构切到最新
- 历史数据保持原状
- 用户编辑时按新结构保存

## 6. 查询建议
- 列表查询默认过滤 deletedAt
- unique key 查询建议限定 app 范围
- 大数据量场景应补充业务索引
