## 1. 日常运维命令
```bash
pnpm dev
pnpm proto:gen
pnpm typecheck
pnpm build
```

## 2. 变更执行 SOP
1. 修改 proto 或代码
2. `pnpm proto:gen`（如涉及 proto）
3. `pnpm typecheck`
4. 本地回归关键链路
5. 提交并发布

## 3. 故障排查
### Mongo 连接失败
- 检查 Mongo 服务状态
- 检查 `MONGO_URI`
- 检查网络与端口

### 端口占用
- 查占用进程并结束
- 重启对应服务

### 新应用未出现
- 确认 proto 文件位置与命名
- 确认已执行 `pnpm proto:gen`
- 重启 server

### 表单渲染失败
- 检查 schema 是否可解析
- 检查 widget 类型是否已注册
- 检查 console/network 错误

## 4. 回滚建议
- 优先代码回滚
- 保持数据库不做破坏性操作
- 回滚后执行最小回归验证
