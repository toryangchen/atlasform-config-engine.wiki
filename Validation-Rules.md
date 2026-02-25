## 1. 校验策略
平台采用前后端双重校验：
- 前端校验：即时反馈
- 后端校验：最终兜底

## 2. 已支持规则
- `required`
- `pattern`
- `json` 格式
- `markdown` 基础结构
- `image` URL 格式
- unique key 唯一性校验

## 3. 组件级 required 行为
- switch/checkbox：必须为 true
- checkbox-group：至少选择 1 项
- array / array<object> / array-image：至少 1 项
- object：必须有有效对象值

## 4. JSON 与 Markdown
- JSON：必须可 `JSON.parse`
- Markdown：执行基本结构检测（例如 fenced block 配对）

## 5. 错误返回原则
- 后端错误信息尽量可直接展示给用户
- 前端不吞错，保留原始 message

## 6. 最佳实践
- required + pattern 组合用于关键字段
- unique key 必须稳定且不可修改
- 复杂字段建议在保存前做业务校验补充
