本页用于帮助你在本地 10 分钟内跑通项目。

在线 Demo（无需本地环境）：https://toryangchen.github.io/atlasform-config-engine/

## 1. 前置依赖
- Node.js 22+
- pnpm 10+
- MongoDB 7+
- `protoc`（仅当你要执行 `pnpm proto:gen` 时需要）

安装 `protoc`（macOS）：
```bash
brew install protobuf
```

## 2. 获取代码与安装
```bash
git clone git@github.com:toryangchen/atlasform-config-engine.git
cd atlasform-config-engine
pnpm install
```

## 3. 启动 MongoDB
方式 A（推荐）：你本地已安装并常驻 MongoDB。

方式 B（脚本启动）：
```bash
bash infra/scripts/dev.sh
```
说明：该脚本会检查 `27017` 端口并尝试拉起 Mongo，然后执行 `pnpm dev`。

## 4. 启动全部服务
```bash
pnpm dev
```

默认端口：
- Server: `http://localhost:3000`
- Admin: `http://localhost:5174`
- Web(Runtime): `http://localhost:5173`

## 5. 最小验证流程
1. 打开 Admin: `http://localhost:5174`
2. 在应用管理页查看应用列表
3. 进入任意应用数据列表页
4. 新增一条数据并保存
5. 在列表中执行编辑、发布、删除操作

## 6. 常用开发命令
```bash
pnpm dev                 # 全量启动
pnpm dev:ui              # 仅启动 admin + web
pnpm dev:server          # 仅启动 server
pnpm proto:gen           # proto 变更后重新生成类型
pnpm typecheck           # 全量类型检查
pnpm build               # 全量构建
```

## 7. 常见启动问题
### 7.1 `ECONNREFUSED 127.0.0.1:27017`
- Mongo 未启动，先启动 Mongo。
- 检查 `MONGO_URI` 是否配置正确。

### 7.2 `protoc not found`
- 安装 protobuf 编译器后重试。

### 7.3 页面可打开但无数据
- 确认 server 是否在 3000 端口。
- 确认 admin/web 的 API 基地址可访问。
