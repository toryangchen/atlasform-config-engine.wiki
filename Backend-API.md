本页给出 Admin 当前依赖的核心 API。

## 1. 基础约定
- Base URL: `http://localhost:3000`
- Header: `x-tenant-id`（默认值 `demo-tenant`）
- Content-Type: `application/json`

## 2. 应用接口
### `GET /apps`
返回应用列表（含 `appId`, `name`, `description`, `protoFile`）。

### `GET /apps/:appId/forms`
返回该应用当前可用的 form schema 列表。

## 3. 数据接口
### `GET /apps/:appId/data?scope=active|deleted|all`
查询应用数据。
- `active`: 默认，仅未删除
- `deleted`: 仅已删除
- `all`: 全量

### `POST /apps/:appId/data`
新增数据（默认写入 DEV）。

### `PATCH /apps/:appId/data/:dataId`
更新数据（更新 DEV）。

### `POST /apps/:appId/data/:dataId/publish`
将当前 DEV 快照发布到 PRD。

### `DELETE /apps/:appId/data/:dataId`
软删除数据（DEV/PRD 均不可查）。

### `GET /apps/:appId/data/unique/:uniqueValue?formName=...`
按 unique key 查询单条数据。

## 4. 响应语义
- 成功：返回实体对象或操作结果
- 失败：标准 Nest 异常结构（message / statusCode / error）

## 5. 状态模型
- DEV：新增/编辑默认更新
- PRD：仅在 publish 后更新
- Deleted：软删除标记，不物理删除

## 6. 错误示例
- 唯一键冲突：409
- 数据不存在：404
- 参数/格式校验失败：400

## 7. 版本说明
当前接口为 V1，后续版本变更会在 Wiki 追加变更记录。
