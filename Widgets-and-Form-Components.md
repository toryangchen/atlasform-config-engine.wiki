## 1. 基础组件映射
- `string` -> Input
- `number` -> InputNumber
- `bool` -> Switch
- `enum` -> Select

## 2. string 扩展 widget
- `textarea`: 多行输入
- `markdown`: 多行输入 + markdown 校验
- `json`: 多行输入 + json 校验
- `image`: 图片上传（保存 URL）

## 3. 数组与对象
- `repeated string` -> Array<String> 表格组件
- `object` -> Drawer 编辑 + 单行预览
- `repeated object` -> Array<Object> 多行表格 + Drawer 编辑

## 4. image 组件说明
### 单图
- `string + ui_widget=image`
- 保存值：`string`（URL）

### 多图
- `repeated string + ui_widget=image`
- 保存值：`string[]`（URL 数组）

## 5. 交互特性
- Array<String> / Array<Object> 支持拖拽排序
- Object / Array<Object> 支持嵌套
- 已处理 object <-> array<object> 的兼容场景

## 6. 自定义组件扩展
可通过 component registry 扩展新类型：
- `registerComponent(type, component)`
- 第三方组件注入
- 为微前端扩展预留
