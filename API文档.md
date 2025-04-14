# API文档

本文档详细介绍SuperEZ提供的API接口。

## API概述

SuperEZ提供了一系列简单易用的API，帮助开发者快速集成和扩展功能。

## 认证与授权

所有API请求需要包含认证信息：

```javascript
// 认证示例
const client = new SuperEZ.Client({
  apiKey: 'your_api_key_here',
  // 其他配置选项
});
```

## 核心API

### 数据操作API

#### `getData(options)`

获取数据记录。

**参数**:
- `options` (Object): 查询选项
  - `filter` (Object): 过滤条件
  - `sort` (Object): 排序规则
  - `limit` (Number): 返回结果数量限制

**返回值**:
- Promise对象，解析为数据记录数组

**示例**:
```javascript
const results = await client.getData({
  filter: { status: 'active' },
  sort: { createdAt: -1 },
  limit: 10
});
```

#### `createData(data)`

创建新数据记录。

**参数**:
- `data` (Object): 要创建的数据

**返回值**:
- Promise对象，解析为新创建的数据记录

**示例**:
```javascript
const newRecord = await client.createData({
  name: '示例数据',
  value: 100,
  status: 'active'
});
```

## 错误处理

所有API错误都会返回标准格式的错误对象：

```javascript
{
  code: 'ERROR_CODE',
  message: '错误描述',
  details: {} // 可选的额外错误详情
}
```

## 速率限制

API请求有速率限制，基本限制为：
- 免费用户: 100次请求/小时
- 标准用户: 1000次请求/小时
- 高级用户: 10000次请求/小时