## Q1: 为什么新增 proto 后，Admin 里看不到应用？
- proto 文件必须位于 `packages/proto-core/proto`。
- 执行 `pnpm proto:gen`。
- 重启 server。

## Q2: 我修改 proto 后，历史数据会被自动迁移吗？
不会。历史数据保持原状；当用户编辑并保存时，按新结构写入。

## Q3: unique key 为什么不能在编辑时修改？
当前策略要求 unique key 在创建后不可变，用于稳定标识与查询。

## Q4: 删除数据是物理删除吗？
不是。是软删除（`deletedAt` 标记）。

## Q5: 为什么发布按钮有时是灰色？
- DEV 与 PRD 无差异
- 或当前记录已满足发布状态

## Q6: image 字段当前如何存储？
保存的是图片 URL（单图为 string，多图为 string[]）。

## Q7: 端口冲突怎么办？
释放被占用端口后重启服务（通常是 3000 / 5174 / 5173）。

## Q8: 详细注解和字段映射规则在哪里？
统一维护在本项目 GitHub Wiki，不放在 README。
