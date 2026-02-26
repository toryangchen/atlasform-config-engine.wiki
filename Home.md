# AtlasForm Config Engine Wiki

欢迎来到 AtlasForm Config Engine 文档中心。

## 项目定位
AtlasForm Config Engine 是一个 Proto 驱动的配置化低代码引擎（非拖拽），目标是支持 3-5 年持续演进的产品化 SaaS 场景。

核心原则：
- 强类型驱动（Proto -> TypeScript -> Runtime）
- 前后端类型共享
- 插件化扩展能力
- 运行时与构建时解耦
- 面向多租户、RBAC、审计等产品能力预留

## 当前能力范围（V1）
- 多应用管理（一个 `.proto` 文件对应一个应用）
- 动态表单渲染（含 `Object`、`Array<Object>`、`image` 等）
- 数据 DEV/PRD 双态管理与发布流程
- 软删除与恢复机制
- Mongo 持久化

## 在线体验
- Web Demo: https://toryangchen.github.io/atlasform-config-engine/

### Demo 截图
**单层表单**

![Single Form](https://raw.githubusercontent.com/toryangchen/atlasform-config-engine/main/docs/images/single_form.png)

**嵌套表单**

![Nested Form](https://raw.githubusercontent.com/toryangchen/atlasform-config-engine/main/docs/images/nested_form.png)

## 读者画像
- 产品/项目经理：先看 [Frontend Admin Guide](./Frontend-Admin-Guide)、[Roadmap](./Roadmap)
- 前端工程师：先看 [Widgets & Form Components](./Widgets-and-Form-Components)
- 后端工程师：先看 [Backend API](./Backend-API)、[Data Model & Persistence](./Data-Model-and-Persistence)
- 运维/交付：先看 [Deployment Guide](./Deployment-Guide)、[Operations & Runbook](./Operations-and-Runbook)

## 文档导航
- [Quick Start](./Quick-Start)
- [Architecture Overview](./Architecture-Overview)
- [Backend API](./Backend-API)
- [Frontend Admin Guide](./Frontend-Admin-Guide)
- [Proto Authoring Guide](./Proto-Authoring-Guide)
- [Widgets & Form Components](./Widgets-and-Form-Components)
- [Validation Rules](./Validation-Rules)
- [Data Model & Persistence](./Data-Model-and-Persistence)
- [Deployment Guide](./Deployment-Guide)
- [Operations & Runbook](./Operations-and-Runbook)
- [Roadmap](./Roadmap)
- [FAQ](./FAQ)

## 推荐阅读顺序
1. [Quick Start](./Quick-Start)
2. [Proto Authoring Guide](./Proto-Authoring-Guide)
3. [Frontend Admin Guide](./Frontend-Admin-Guide)
4. [Backend API](./Backend-API)
5. [Deployment Guide](./Deployment-Guide)

## 文档维护约定
- README 只保留项目介绍与运行方式。
- 细粒度实现规则（例如 Proto 注解解析）统一维护在 Wiki。
- 每次功能发布后，至少同步更新以下页面：
  - Backend API
  - Widgets & Form Components
  - Validation Rules
  - FAQ
