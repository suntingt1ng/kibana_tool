# Kibana DSL 查询生成工具

一个用于生成 Kibana DSL 查询语句的 Web 工具，帮助快速构建 Elasticsearch 查询。

## 功能特性

- **账号查询** - 批量查询多个账号（terms 匹配）
- **脚本查询** - 多字段模糊匹配关键词（wildcard）
- **单字段查询** - 自定义字段 + 匹配方式
- **多条件查询** - 多字段组合查询，支持 AND/OR 逻辑

## 支持的匹配方式

| 匹配方式 | 说明 |
|---------|------|
| `term` | 精确匹配单个值 |
| `terms` | 批量精确匹配多个值 |
| `wildcard` | 模糊查询（支持 * 通配符） |
| `query_string` | 全文检索 |

## 使用方式

1. 直接用浏览器打开 `kibana-tool.html`
2. 选择查询类型
3. 填入字段和匹配值
4. 点击「生成查询」获取 DSL

## 多条件查询示例

```
条件1: account  | terms   | 123
                 |         | 456
                 |         | 789
条件2: deviceId  | term    | abc123
组合: AND
```

生成：
```json
{
  "query": {
    "bool": {
      "must": [
        { "terms": { "account": ["123", "456", "789"] } },
        { "term": { "deviceId": "abc123" } }
      ]
    }
  }
}
```

## 技术说明

- 纯前端实现，无需后端
- 数据存储在浏览器本地（LocalStorage）
- 支持保存自定义查询场景

## License

MIT
