## 1. 部署概览
推荐采用前后端分离部署：
- Server 独立部署（NestJS）
- Admin/Web 静态资源部署（Nginx/CDN）
- Mongo 独立托管

## 2. 后端部署
### 构建
```bash
pnpm --filter @lowcode/server build
```

### 启动
```bash
pnpm --filter @lowcode/server start
```

### 环境变量
- `MONGO_URI`（必需）

## 3. 前端部署
### 构建
```bash
pnpm --filter @lowcode/admin build
pnpm --filter @lowcode/web build
```

### 产物
- `apps/admin/dist`
- `apps/web/dist`

## 4. 反向代理建议
- `/api/*` 转发到 server
- 静态资源走 CDN 缓存
- 生产环境启用 gzip/brotli

## 5. Docker 参考
- `infra/docker/server.Dockerfile`
- `infra/docker/web.Dockerfile`

> 当前为基础样例，建议补全多阶段构建、健康检查、运行时配置注入。

## 6. 上线检查清单
- Mongo 连通性验证
- API 健康检查
- Admin 核心链路回归
- 发布流程回归
- 关键日志与告警配置
